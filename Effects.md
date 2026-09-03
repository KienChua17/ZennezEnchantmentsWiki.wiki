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

Công thức scale:

```text
raw = base + per-level × (level - 1)
```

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

Dynamic:

```yaml
- type: EXPLOSION
  power-base: 1.0
  power-scale-by: attacker_fall_speed
  power-scale-factor: 0.8
  break-blocks: false
  target: "@Victim"
```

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

## NO_SINK

```yaml
- type: NO_SINK
  surfaces: [LAVA, WATER]
  target: "@Victim"
```

Chỉ hoạt động với Player. Nếu player đang ở/nhô trên material thuộc `surfaces`:

- set velocity Y = 0;
- reset fall distance;
- không đặt block.

Nếu không khai báo surfaces, mặc định `LAVA` + `WATER`.

## PULL_NEARBY_ITEMS

```yaml
- type: PULL_NEARBY_ITEMS
  radius: 8.0
  materials: [RAW_IRON, RAW_GOLD, DIAMOND]
  pull-speed: 0.35
  target: "@Attacker"
```

- target phải là Player;
- quét entity Item trong cube radius;
- `materials` trống = kéo mọi dropped item;
- item được set velocity hướng về player.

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
