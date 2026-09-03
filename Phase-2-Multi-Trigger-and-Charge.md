# Phase 2 — Multi-trigger & Charge

## Multi-trigger

Phase 2 đổi từ:

```yaml
trigger:
  type: ON_HIT_PLAYER
effect:
  - ...
```

sang:

```yaml
triggers:
  - type: ON_HIT_PLAYER
    chance: 30
    cooldown: 2
    effect:
      - ...

  - type: ON_KILL
    chance: 100
    cooldown: 0
    effect:
      - ...
```

Mỗi trigger có riêng:

- `type`
- `chance`
- `cooldown`
- `conditions`
- `effect`

## Cooldown độc lập

Engine tạo cooldown key kiểu:

```text
TriggerType#triggerIndex
```

Ví dụ cùng enchant:

```yaml
triggers:
  - type: ON_MOVE
    cooldown: 1.0
  - type: FIRE
    cooldown: 0.0
```

`ON_MOVE` đang cooldown không khóa `FIRE`.

## Charge

`ADD_CHARGE` lưu state bằng ConcurrentHashMap:

```text
UUID:enchant-id -> {current, max}
```

Ví dụ tích 3 charge:

```yaml
- type: ON_SHIELD_BLOCK
  chance: 100
  cooldown: 0
  effect:
    - type: ADD_CHARGE
      amount: 1
      max-charge: 3
      target: "@Victim"
```

Kiểm tra đầy:

```yaml
conditions: "%charge_full% == true : %allow%"
```

Tiêu thụ:

```yaml
- type: CONSUME_CHARGE
  target: "@Attacker"
```

## Persistence

Charge hiện **không lưu database/file**.

Nó mất khi:

- restart server;
- disable/re-enable plugin;
- `/ze reload` vì `ChargeManager.clear()` được gọi.

## Ví dụ Shield Charge

```yaml
shield-charge:
  id: shield-charge
  display-name: "&bShield Charge"
  max-level: 3
  rarity: EPIC
  applicable-items: [SHIELD, SWORD, AXE]
  conflicts: []

  triggers:
    - type: ON_SHIELD_BLOCK
      chance: 100.0
      cooldown: 0.0
      effect:
        - type: ADD_CHARGE
          amount: 1
          max-charge: 3
          target: "@Victim"

    - type: ON_HIT
      chance: 100.0
      cooldown: 0.0
      conditions: "%charge_full% == true : %allow%"
      effect:
        - type: DAMAGE
          base: 3.0
          per-level: 1.0
          target: "@Victim"
        - type: KNOCKBACK
          strength: 1.5
          target: "@Victim"
        - type: CONSUME_CHARGE
          target: "@Attacker"
```

> Lưu ý: charge thuộc player + enchant ID. Hãy đảm bảo `ADD_CHARGE` và `CONSUME_CHARGE` resolve đúng player mà bạn muốn.
