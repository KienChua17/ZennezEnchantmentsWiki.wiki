# Trigger Reference

Mỗi trigger có:

```yaml
- type: ON_HIT_PLAYER
  chance: 30.0
  cooldown: 2.0
  conditions: "..."
  effect:
    - ...
```

- `chance`: clamp `0..100`
- `cooldown`: giây, tối thiểu 0
- Phase 2: cooldown được key theo **enchant + trigger index**, nên hai trigger của cùng enchant không khóa lẫn nhau.

## Nguồn item được scan

### Chỉ main hand

Các nhóm combat/action sau chủ yếu đọc enchant từ item main hand:

- `ON_HIT`
- `ON_HIT_PLAYER`
- `ON_HIT_MOB`
- `ON_KILL`
- `ON_BLOCK_BREAK`
- `ON_INTERACT`
- `BITE_HOOK`
- `DEATH`
- `ON_BOW_SHOOT`
- `ON_PROJECTILE_HIT`
- `EAT`

### Main hand + offhand

`ON_SHIELD_BLOCK` scan main hand và offhand.

### Main hand + offhand + armor

Các trigger còn lại dùng nhóm scan rộng này, ví dụ passive/damage/move/glide/sneak/totem.

Nếu cùng một enchant ID có trên nhiều slot, engine dùng **level cao nhất** cho lần kích hoạt.

## Trigger list

| Trigger | Khi nào chạy |
|---|---|
| `ON_HIT` | Alias chung cho hit player hoặc mob |
| `ON_HIT_PLAYER` | Player gây damage vào player |
| `ON_HIT_MOB` | Player gây damage vào LivingEntity không phải player |
| `ON_KILL` | Player được Bukkit ghi nhận là killer |
| `ON_BLOCK_BREAK` | Player phá block |
| `ON_TAKE_DAMAGE` | Player nhận damage |
| `ON_BOW_SHOOT` | Player bắn BOW/CROSSBOW |
| `ON_PROJECTILE_HIT` | Projectile đã lưu enchant lúc shoot va chạm |
| `ON_INTERACT` | Right click air/block |
| `PASSIVE_TICK` | Chạy theo `general.passive-interval-ticks` |
| `BITE_HOOK` | Chỉ `PlayerFishEvent.State.CAUGHT_FISH` |
| `DEATH` | Player chết |
| `EAT` | Consume item |
| `ELYTRA_FLY` | Khi bắt đầu glide và lặp trong passive tick nếu vẫn gliding |
| `EXPLOSION` | Player nhận damage do block/entity explosion |
| `FALL_DAMAGE` | Damage cause `FALL` hoặc `FLY_INTO_WALL` |
| `FIRE` | FIRE/FIRE_TICK/LAVA/HOT_FLOOR/CAMPFIRE |
| `JUMP` | Paper `PlayerJumpEvent` |
| `ON_SNEAK` | Khi chuyển sang trạng thái sneak |
| `ON_TOTEM_POP` | `EntityResurrectEvent` của player |
| `ON_MOVE` | `PlayerMoveEvent` nhưng chỉ khi đổi block/world |
| `ON_SHIELD_BLOCK` | Player đang `isBlocking()` khi nhận EntityDamageByEntityEvent |

## ON_MOVE

Không chạy mỗi thay đổi yaw/pitch. Chỉ chạy nếu khác:

- block X;
- block Y;
- block Z;
- world.

Điều này giảm tải so với xử lý mọi `PlayerMoveEvent`.

## ON_SHIELD_BLOCK

Implementation kiểm tra:

```text
event entity là Player
player.isBlocking() == true
```

Nó không tự kiểm tra một loại khiên custom; source enchant có thể ở main/offhand.

## CANCEL_EVENT với trigger

`CANCEL_EVENT` chạy đồng bộ ngay trong event hiện tại. Nó chỉ có tác dụng khi event đó implements `Cancellable`.

Ví dụ hợp lệ:

```yaml
- type: FIRE
  chance: 100
  cooldown: 0
  effect:
    - type: CANCEL_EVENT
      target: "@Victim"
```
