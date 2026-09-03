# Targets & Conditions

## Targets

### @Victim

```yaml
target: "@Victim"
```

Entity nạn nhân trong context trigger.

### @Attacker

```yaml
target: "@Attacker"
```

Player attacker trong context.

### @Block

```yaml
target: "@Block"
```

Block của event, nếu trigger có block context.

### @Trench{radius=X}

```yaml
target: "@Trench{radius=2}"
```

Tạo danh sách block hình vuông ở cùng Y với origin:

```text
(2r + 1) × (2r + 1)
```

`radius=2` => 25 block.

### @NearestPlayer{radius=X}

```yaml
target: "@NearestPlayer{radius=8}"
```

Tìm player gần origin nhất trong radius, loại owner khỏi kết quả.

### @AllPlayers

```yaml
target: "@AllPlayers"
```

Resolve toàn bộ player online.

### Target sai/không nhận diện

Target không match các cú pháp trên sẽ fallback về `owner`.

## Origin target

Resolver ưu tiên:

1. block context
2. victim
3. attacker
4. owner

## Conditions

Có thể đặt condition ở:

### Trigger-level

```yaml
- type: ON_HIT
  conditions: "%charge_full% == true : %allow%"
  effect:
    ...
```

Hoặc list:

```yaml
conditions:
  - "%attacker_is_sprinting% == true : %allow%"
  - "%victim_health_percentage% <= 50% : %allow%"
```

### Effect-level

```yaml
- type: IGNITE
  target: "@Victim"
  conditions: "%attacker_is_critical% == true : %allow%"
```

## Operators

```text
==
!=
<
>
<=
>=
contains
```

So sánh số tự động nếu cả hai phía parse được Number. Nếu không, `==`/`!=` dùng string không phân biệt hoa thường.

## Actions

### %allow%

```yaml
conditions: "%attacker_health_percentage% < 20% : %allow%"
```

Nếu expression không match → không cho effect/trigger chạy.

### %disallow%

```yaml
conditions: "%victim_is_on_fire% == true : %disallow%"
```

Nếu expression match → chặn.

### %chance%

```yaml
conditions: "%attacker_is_critical% == true : %chance%+25"
```

Nếu match, cộng chance delta.

Trigger chance cuối clamp `0..100`.

## Placeholder cơ bản

```text
%health%
%health_percentage%
%is_critical%
%is_sprinting%
%is_on_fire%
%is_under_water%
%is_sneaking%
%is_gliding%
%fall_speed%
%biome%
%block%
%block_type%
%material%
%block_below%
%held_item%
%item%
%charge_current%
%charge_full%
```

## Prefix role

Có thể dùng:

```text
%attacker_health%
%attacker_health_percentage%
%attacker_is_critical%
%attacker_is_sprinting%
%attacker_is_on_fire%
%attacker_is_under_water%
%attacker_is_sneaking%
%attacker_is_gliding%
%attacker_fall_speed%

%victim_health%
%victim_is_gliding%
%victim_fall_speed%

%NearestPlayer_health%
%NearestPlayer_is_sprinting%
...
```

Parser normalize:

- chữ hoa/thường;
- dấu `-` thành `_`;
- khoảng trắng thành `_`.

Vì vậy `%health percentage%` và `%health_percentage%` cùng được normalize về kiểu tương thích.

## block_below

Nếu role resolve ra LivingEntity:

```text
block ngay dưới entity, offset Y -0.1
```

Nếu không có entity nhưng có block context:

```text
block relative (0, -1, 0)
```

## charge_current / charge_full

Charge được đọc theo:

```text
player + enchant id hiện tại
```

Nếu placeholder không có prefix, ưu tiên entity role hiện tại/owner.

`%charge_full% == true` chỉ true khi `max > 0` và `current >= max`.

## Critical

Code hiện coi critical khi:

- `fallDistance > 0`;
- không on ground;
- không trong water;
- không vehicle;
- không sprint;
- không Blindness.
