# Item Modifiers

`item-modifiers:` là thuộc tính **cố định của item**, nằm ngang hàng với `triggers:`. Nó không có `chance` hay `cooldown`.

## Ví dụ

```yaml
totem-stacker:
  id: totem-stacker
  display-name: "&eStacked Totem"
  description: "Cho phép Totem stack tối đa %max_stack%, không thể bỏ vào container"
  max-level: 1
  rarity: LEGENDARY
  applicable-items: [TOTEM_OF_UNDYING]
  conflicts: []

  item-modifiers:
    max-stack-size: 3
    max-total-in-inventory: 9
    block-container-storage: true
    soulbound: true
```

Enchant chỉ có `item-modifiers` **không bắt buộc phải có `trigger:` hoặc `triggers:`**.

## max-stack-size

```yaml
item-modifiers:
  max-stack-size: 3
```

- Range hợp lệ: `1..99`.
- Khi ép enchant thành công, plugin set max stack trực tiếp lên `ItemMeta`.
- Khi item bị rewrite enchant, modifier được tính lại từ toàn bộ enchant đang có.
- Nếu nhiều enchant cùng định nghĩa `max-stack-size`, **giá trị nhỏ nhất thắng** để không enchant khác vô tình nới giới hạn.
- Khi enchant max-stack cuối cùng bị gỡ, Zennez khôi phục max-stack override cũ của item (nếu item đã có từ plugin khác); nếu trước đó không có override thì clear về default của Material.

Paper 1.21.x giới hạn custom max stack trong khoảng `1..99`.

### Placeholder description

```text
%max_stack%
```

được thay bằng giá trị `max-stack-size` trên custom enchant book.

## max-total-in-inventory

```yaml
item-modifiers:
  max-total-in-inventory: 9
```

Giới hạn **tổng amount của item mang đúng enchant ID này** trong toàn bộ `PlayerInventory`, không phụ thuộc item được chia thành bao nhiêu stack.

Ví dụ `max-total-in-inventory: 9`:

- đang có 8, nhặt thêm 1 -> nhận đủ thành 9;
- đang có 9, nhặt thêm 1 -> item thứ 10 vẫn nằm/rơi ngoài đất;
- đang có 8, nhặt stack 3 -> nhận đúng 1, còn 2 ở mặt đất;
- đang có 9 item thường và ép enchant giới hạn lên item thứ 10 -> enchant vẫn ép thành công, nhưng item vừa vượt ngưỡng được thả ra đất;
- `max-stack-size` và `max-total-in-inventory` độc lập: ví dụ stack tối đa 3, tổng tối đa 9 = tối đa 3 stack x 3.

Enforcement gồm 2 lớp:

1. **Event-driven** cho pickup, click/drag inventory, craft và thao tác ép enchant để xử lý ngay.
2. **Paper `PlayerInventorySlotChangeEvent`** bắt thay đổi slot player (kể cả nhiều đường `/give`/API direct write), cộng thêm **safety reconciliation mỗi 20 ticks** trên `EntityScheduler` nếu plugin khác bypass event.

Phần overflow luôn bị **remove đúng amount dư khỏi PlayerInventory rồi drop tại chân player**, không bị xóa. Với pickup stack ngoài đất, plugin nhận đúng phần còn chỗ dưới cap và để phần dư tiếp tục nằm trên mặt đất.

Nếu một ItemStack mang nhiều enchant đều có `max-total-in-inventory`, stack đó được tính vào **từng limit tương ứng**. Khi cần drop overflow, plugin loại lượng tối thiểu cần thiết để tất cả giới hạn còn lại hợp lệ.

### Placeholder description

Có thể dùng:

```text
%max_total%
%max_total_in_inventory%
```

## block-container-storage

```yaml
item-modifiers:
  block-container-storage: true
```

Nếu item có ít nhất một custom enchant bật flag này, item chỉ được lưu trong `PlayerInventory`.

Bị chặn khi đích là inventory khác PlayerInventory, ví dụ:

- Chest / Trapped Chest
- Ender Chest
- Barrel
- Shulker Box
- Hopper / Hopper Minecart
- Dropper / Dispenser
- Furnace / Blast Furnace / Smoker
- Brewing Stand
- Anvil / Smithing / Grindstone / Crafting grid
- Merchant inventory
- GUI/container của plugin như `/pv`, AxVault, vault custom...

Listener không hard-code tên container/plugin. Nó kiểm tra **inventory đích có phải `PlayerInventory` hay không**.

### Các đường di chuyển được bảo vệ

- `InventoryClickEvent`
  - đặt cursor vào container;
  - shift-click PlayerInventory → container;
  - hotbar number-key swap;
  - offhand swap;
- `InventoryDragEvent`
- `InventoryMoveItemEvent`
- `InventoryPickupItemEvent` để chặn hopper/hopper minecart nhặt item restricted từ mặt đất.

### Vẫn được phép

- giữ item trong inventory player;
- đổi slot/hotbar/offhand trong PlayerInventory;
- quăng item xuống đất;
- player khác nhặt item lên;
- lấy item restricted đã lỡ tồn tại trong container **ra ngoài** về player inventory/cursor.

> API không thể ngăn một plugin bên thứ ba cố tình bypass Bukkit inventory events và ghi thẳng ItemStack vào database riêng của nó. Với GUI `/pv` thông thường, thao tác click/drag vào GUI vẫn bị chặn.


## soulbound

```yaml
item-modifiers:
  soulbound: true
```

Soulbound bind UUID owner vào PDC item khi enchant được ép/admin-enchant/enchanting-table.

Hành vi:

- item không xuất hiện trong death drops;
- nếu `keepInventory` vốn đang tắt, plugin chỉ giữ soulbound ở **đúng slot PlayerInventory cũ**, còn item thường vẫn drop như bình thường;
- manual drop bằng Q vẫn cho phép;
- player khác không thể pickup item soulbound đã bind owner;
- inventory click/drag của player khác trên item owner-bound bị cancel;
- trigger Zennez không chạy nếu bằng cách nào đó player đang cầm/mặc soulbound của UUID khác.

`block-container-storage` và `soulbound` là hai flag độc lập: soulbound không tự cấm owner bỏ item vào chest/container. Nếu muốn cả hai, bật cả hai.

> Một plugin bên thứ ba có thể bypass hoàn toàn Bukkit events bằng cách serialize/ghi ItemStack thẳng vào database hoặc inventory nội bộ. Zennez chặn các đường Bukkit event thông thường, nhưng không thể can thiệp code nội bộ của plugin khác nếu nó không phát event.
