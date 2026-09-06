# Effect Reference

Mỗi effect:

```yaml
- type: DAMAGE
  ...
  target: "@Victim"
  conditions: "..."
```

## DAMAGE

```yaml
- type: DAMAGE
  mode: FLAT
  base: 2.0
  per-level: 1.0
  target: "@Victim"
```

Modes:

- `FLAT`
- `PERCENT_MAX_HEALTH`
- `PERCENT_CURRENT_HEALTH`
- `PERCENT_DAMAGE_TAKEN` — phản damage theo `%` sát thương thật của `EntityDamageEvent` hiện tại

Công thức scale:

```text
raw = base + per-level × (level - 1)
```

### PERCENT_DAMAGE_TAKEN

Dùng cho enchant phòng thủ kiểu gai:

```yaml
- type: DAMAGE
  mode: PERCENT_DAMAGE_TAKEN
  base: 15.0
  per-level: 5.0
  target: "@Attacker"
```

Công thức:

```text
percent = base + per-level × (level - 1)
damage = event.getFinalDamage() × percent / 100
```

Khi dùng với `ON_TAKE_DAMAGE` và target `@Attacker`, damage phản lại được credit cho defender/owner của enchant.

## POTION_EFFECT

```yaml
- type: POTION_EFFECT
  potion: STRENGTH
  duration-per-level: 20
  amplifier: 0
  amplifier-per-level: 0
  ambient: false
  particles: true
  icon: true
  target: "@Attacker"
```

Nếu dùng `duration-per-level`, code hiện tính:

```text
ticks = duration-per-level × level
```

Nếu không có, dùng `duration`.

## HEAL

### FLAT

```yaml
- type: HEAL
  base: 2.0
  per-level: 1.0
  target: "@Attacker"
```

### PERCENT_DAMAGE_DEALT

```yaml
- type: HEAL
  mode: PERCENT_DAMAGE_DEALT
  base: 3.0
  per-level: 1.0
  target: "@Attacker"
```

Phần trăm:

```text
percent = base + per-level × (level - 1)
heal = event.getFinalDamage() × percent / 100
```

Mode này cần context event là `EntityDamageEvent`.

## KNOCKBACK

```yaml
- type: KNOCKBACK
  strength: 1.5
  per-level: 0.2
  vertical: 0.35
  target: "@Victim"
```

## SUMMON

```yaml
- type: SUMMON
  entity: ZOMBIE
  count: 2
  target: "@Victim"
```

`entity-type` cũng được chấp nhận như alias.

## COMMAND

```yaml
- type: COMMAND
  command: "eco give {attacker} 100"
  target: "@Attacker"
```

Placeholder command:

```text
{player}
{attacker}
{victim}
{target}
{level}
{x}
{y}
{z}
{world}
```

Lệnh chạy bằng console qua GlobalRegionScheduler.

## LIGHTNING

```yaml
- type: LIGHTNING
  effect-only: true
  target: "@Victim"
```

- `false`: lightning thật
- `true`: visual lightning effect

## EXPLOSION

Cố định:

```yaml
- type: EXPLOSION
  power: 2.0
  set-fire: false
  break-blocks: false
  target: "@Victim"
```

Dynamic / scale theo level:

```yaml
- type: EXPLOSION
  power-base: 3.0
  per-level: 1.0
  power-scale-by: attacker_fall_speed
  power-scale-factor: 0.8
  break-blocks: false
  target: "@Victim"
```

`per-level` cộng theo `level - 1` vào explosion power.

Công thức:

```text
power = power-base + dynamicValue × power-scale-factor
```

Dynamic keys hiện hỗ trợ:

- `attacker_fall_speed`
- `victim_fall_speed`
- `fall_speed`

Power cuối bị clamp `0..100`.

## SOUND

```yaml
- type: SOUND
  sound: ITEM_FIRECHARGE_USE
  volume: 1.0
  pitch: 1.0
  target: "@Attacker"
```

## PARTICLE

```yaml
- type: PARTICLE
  particle: FLAME
  count: 10
  offset-x: 0.3
  offset-y: 0.5
  offset-z: 0.3
  extra: 0.0
  target: "@Victim"
```

## CANCEL_EVENT

```yaml
- type: CANCEL_EVENT
  target: "@Victim"
```

Target không thay đổi event được cancel; effect cancel trực tiếp context event.

## DURABILITY

```yaml
- type: DURABILITY
  amount: 1
  amount-per-level: 0
  use-enchanted-item: true
  break-item: true
  target: "@Attacker"
```

`amount > 0` tăng damage item (mất durability).  
`amount < 0` hồi durability.

Nếu `use-enchanted-item: true`, ưu tiên source item chứa enchant.

## CONSUME_ITEM

```yaml
- type: CONSUME_ITEM
  material: DIAMOND
  amount: 1
  partial: false
  target: "@Attacker"
```

Chỉ hoạt động khi target resolve ra Player.

## IGNITE

```yaml
- type: IGNITE
  duration-per-level: 60
  target: "@Victim"
```

Hoặc dùng `duration`.

## MOVEMENT_CONTROL

### SURFACE_HOLD — packet collision (1.3.1+)

```yaml
- type: MOVEMENT_CONTROL
  mode: SURFACE_HOLD
  surfaces: [LAVA, WATER]
  axis: Y
  hold-value: 0
  target: "@Victim"
```

Từ **1.3.1**, đường `axis: Y` + `hold-value: 0` mô phỏng nguyên lý **LiquidWalk/Jesus client-side** bằng fake block packet:

1. World thật vẫn là `WATER`/`LAVA`.
2. Chỉ player đang có enchant nhận fake `BARRIER` ở đúng các ô liquid giao với footprint dưới chân + một footprint dự đoán ngắn phía trước.
3. Client coi các ô đó có collision rắn nên tự walk/sprint/jump bằng physics vanilla.
4. Khi player đi khỏi, tháo enchant, teleport hoặc `/ze reload`, plugin gửi lại `BlockData` thật để restore.

Đường walker này **không** gọi `event.setTo`, không teleport mỗi tick, không `setGravity(false)` và không clamp Y velocity. Vì vậy jump Y dương và tốc độ X/Z không bị controller can thiệp. Packet được batch qua `Player#sendMultiBlockChange`; thế giới server không bị sửa.

Từ **1.3.2**, khi packet walker thực sự đứng trên `LAVA`, controller cũng xóa `fireTicks`/visual fire mỗi tick. Lý do: fake block chỉ thay collision phía client, server vẫn thấy lava thật và có thể bật overlay cháy. Damage lava vẫn là cơ chế riêng; muốn miễn damage tiếp tục dùng trigger `FIRE` + `CANCEL_EVENT`. `CANCEL_EVENT` trên fire damage cũng chủ động extinguish victim để overlay không còn lưu sau event.

Lưu ý kỹ thuật: vanilla protocol không có một BlockState vừa là `BARRIER` collision vừa giữ nguyên render `WATER/LAVA`. Vì vậy client có thể thấy một vài ô liquid ngay dưới chân bị thiếu render tạm thời. Controller chỉ fake footprint nhỏ thay vì carpet 3x3/5x5 để giảm hiện tượng này.

`axis` vẫn hỗ trợ `X`, `Y`, `Z`, `ALL`/`XYZ`. Các mode hold-value khác 0 hoặc X/Z là opt-in velocity control; LiquidWalk nên dùng đúng `axis: Y`, `hold-value: 0`.

### IMPULSE

```yaml
- type: MOVEMENT_CONTROL
  mode: IMPULSE
  offset: { x: 0, y: 2.0, z: 0 }
  target: "@Victim"
```

`offset` là **độ lệch vị trí tính bằng block** và chỉ áp dụng một lần. Ví dụ `y: 2.0` đưa player lên đúng 2 block. `x`, `y`, `z` mặc định `0`; velocity hiện tại được giữ nguyên và nếu Y dương thì fall distance được reset. Không dùng Jump Boost/potion.

### Backward compatibility: NO_SINK

Config cũ vẫn chạy:

```yaml
- type: NO_SINK
  surfaces: [LAVA, WATER]
  target: "@Victim"
```

Nội bộ nó được chuyển sang `MOVEMENT_CONTROL/SURFACE_HOLD`, `axis: Y`, `hold-value: 0`, nên từ 1.3.1 cũng dùng packet collision. Enchant mới nên dùng `MOVEMENT_CONTROL`.

## PULL_NEARBY_ITEMS

```yaml
- type: PULL_NEARBY_ITEMS
  radius: 8.0
  materials: [RAW_IRON, RAW_GOLD, DIAMOND]
  pull-speed: 0.35
  target: "@Attacker"
```

- target phải là Player;
- từ **1.2.1**, scan dùng `Player#getNearbyEntities(radius, radius, radius)` rồi lọc đúng entity `Item`, loại bỏ đường helper/predicate cũ và giúp debug số entity match rõ ràng;
- `materials` được match với `ItemStack#getType()` của dropped item;
- velocity được ghi trên `EntityScheduler` của chính từng Item;
- lực kéo dùng vector tuyệt đối hướng về player + 10% carry velocity cũ, nên gravity cũ không còn lấn át `pull-speed`;
- `materials` trống = kéo mọi dropped item;
- bật `general.save-debug-context: true` để console in số item match mỗi lần effect chạy.

## ADD_CHARGE

```yaml
- type: ADD_CHARGE
  amount: 1
  max-charge: 3
  target: "@Victim"
```

Charge key:

```text
player UUID + enchant ID
```

## CONSUME_CHARGE

```yaml
- type: CONSUME_CHARGE
  target: "@Attacker"
```

Reset `current` về 0, giữ `max` hiện tại.

## EXTEND_COMBAT_TAG

```yaml
- type: EXTEND_COMBAT_TAG
  extra-seconds: 8
  target: "@Victim"
```

Effect này **cố ý chỉ nhận `@Victim`**. Target khác sẽ bị bỏ qua. Xem [[CelestCombat-Integration]].
