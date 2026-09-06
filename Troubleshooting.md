# Troubleshooting

## Enchant không load

Xem console:

```text
Failed to load enchant block '...'
```

Các lỗi thường gặp:

- `triggers:` có item không phải map;
- trigger type sai enum;
- effect type sai enum;
- trigger không có `effect` list;
- enchant không có `trigger` hoặc `triggers`.

## Enchant không kích hoạt

Kiểm tra:

1. Enchant có thực sự nằm trong PDC item không?
2. Trigger scan đúng slot không?
3. `chance` có > 0?
4. Cooldown đang chạy?
5. Trigger condition có pass?
6. Effect condition có pass?
7. Target có resolve được entity/block?
8. Material/effect enum có viết đúng tên Bukkit?

## ON_MOVE không chạy khi quay đầu

Đúng thiết kế. `ON_MOVE` chỉ chạy khi đổi block X/Y/Z hoặc world, không chạy chỉ vì yaw/pitch thay đổi.

## BITE_HOOK móc entity không chạy

Đúng thiết kế. Chỉ state `CAUGHT_FISH` được tính.

## Lifesteal hồi 0

`PERCENT_DAMAGE_DEALT` cần context event là `EntityDamageEvent`. Nên dùng với `ON_HIT_PLAYER`, `ON_HIT_MOB` hoặc damage trigger phù hợp.

## EXTEND_COMBAT_TAG không làm gì

- kiểm tra CelestCombat có enabled;
- kiểm tra build có API one-way phù hợp;
- xem warning console;
- không bật self-tag fallback nếu chưa test fork.

## Charge mất sau reload

Đúng implementation hiện tại. `/ze reload` gọi `charges.clear()`.

## Vault cost không chạy

Kiểm tra:

- Vault đã load;
- economy provider đã load;
- `economy.require-vault-for-money-costs`;
- player đủ balance.

## Sách không ép được

Kiểm tra:

- kéo sách vào **player inventory**, không phải custom GUI;
- đúng `applicable-items`;
- không conflict;
- đủ min player level;
- đủ XP level;
- đủ tiền;
- level mới phải cao hơn level hiện có.

## Material filter không hoạt động

`PULL_NEARBY_ITEMS.materials` và `NO_SINK.surfaces` dùng `Material.matchMaterial`. Dùng tên Material Bukkit/Minecraft hợp lệ, ví dụ:

```text
LAVA
WATER
RAW_IRON
DIAMOND
```

## SOUND / PARTICLE không chạy

Tên enum sai sẽ bị bỏ qua. Dùng đúng tên `Sound` / `Particle` của API server đang chạy.


## Totem Stacker không stack được

Kiểm tra:

- enchant đã thực sự được ép lên item;
- `item-modifiers.max-stack-size` nằm trong `1..99`;
- item có component khác xung đột với max-stack-size hay không;
- item cũ được tạo trước update có thể cần được rewrite/re-apply enchant để modifier được ghi vào ItemMeta.

## Item restricted vẫn vào `/pv`

GUI `/pv` dạng Inventory Bukkit bình thường sẽ bị chặn. Nếu plugin vault không dùng Inventory event mà tự serialize item trực tiếp từ một API/menu riêng, Zennez không thể bắt thao tác database nội bộ của plugin đó chỉ bằng Bukkit inventory listener.


## PULL_NEARBY_ITEMS không hút item

Bản **1.2.1** thay hẳn đường scan sang `Player#getNearbyEntities(...)`, lọc `Item` sau khi scan và set velocity tuyệt đối trên scheduler của từng item. Kiểm tra thêm:

- target phải resolve thành Player;
- `radius > 0`;
- `pull-speed > 0`;
- material trong `materials` phải đúng item rơi thực tế, ví dụ ore block khác `RAW_IRON`;
- với `PASSIVE_TICK`, effect chỉ được gọi theo `general.passive-interval-ticks`;
- bật `general.save-debug-context: true`: log `PULL_NEARBY_ITEMS ... matched=N` giúp phân biệt lỗi trigger (`không có log`) với lỗi filter (`matched=0`) và lỗi movement (`matched>0`).

## Player vẫn chìm với NO_SINK / SURFACE_HOLD

Dùng bản **1.3.1+**. Walker `axis: Y` + `hold-value: 0` dùng fake `BARRIER` packet riêng cho player, không còn clamp movement. Kiểm tra:

- enchant có nằm ở main/offhand/armor khi `ON_MOVE` chạy;
- trigger `chance: 100`, `cooldown: 0` trong lúc test;
- `surfaces` có đúng `WATER`/`LAVA`;
- plugin packet/anti-cheat khác có đang gửi block update hoặc correction packet sau Zennez hay không;
- Grim/Vulcan có flag LiquidWalk/Fly không, vì anti-cheat server vẫn nhìn thấy world thật là liquid.

Fake block chỉ tồn tại phía client enchant-holder; world thật không đổi.


## Lava Walker không mất overlay lửa

Từ `1.3.2`, packet `SURFACE_HOLD` trên `LAVA` clear `fireTicks` và visual fire trong lúc player đang thật sự ở footprint lava. Ngoài ra `FIRE + CANCEL_EVENT` cũng extinguish victim ngay khi hủy fire/lava damage.

Nếu vẫn thấy overlay:

- xác nhận đang chạy jar/source `1.3.2+`;
- kiểm tra plugin khác có set lại `fireTicks`/visual fire sau Zennez không;
- kiểm tra enchant walker vẫn active và fake floor đang được arm;
- `CANCEL_EVENT` chỉ miễn damage nếu trigger `FIRE` thật sự kích hoạt (`chance: 100`, `cooldown: 0` khi test).

## max-total-in-inventory không chặn /give ngay lập tức

Paper 1.21.11 có `PlayerInventorySlotChangeEvent`, nên `/give` và phần lớn API direct-add được phát hiện ngay khi slot PlayerInventory thay đổi. Zennez vẫn chạy safety reconciliation trên EntityScheduler mỗi `20 ticks`; nếu plugin khác bypass cả slot-change event thì phần dư có thể tồn tại tối đa khoảng 1 giây trước khi bị drop. Pickup và drag/drop enchant được xử lý theo event riêng.
