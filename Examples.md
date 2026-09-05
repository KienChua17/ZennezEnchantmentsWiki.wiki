# Ví dụ Enchant

## 1. Fire Strike

```yaml
fire-strike:
  id: fire-strike
  display-name: "&cFire Strike"
  description: "Đốt mục tiêu khi critical"
  max-level: 3
  rarity: EPIC
  applicable-items: [SWORD, AXE]
  conflicts: []

  triggers:
    - type: ON_HIT_PLAYER
      chance: 30.0
      cooldown: 2.0
      effect:
        - type: IGNITE
          duration-per-level: 60
          target: "@Victim"
          conditions: "%attacker_is_critical% == true : %allow%"
        - type: SOUND
          sound: ITEM_FIRECHARGE_USE
          volume: 1.0
          pitch: 1.0
          target: "@Attacker"
```

## 2. Lava Walker

```yaml
lava-walker:
  id: lava-walker
  display-name: "&6Lava Walker"
  max-level: 1
  rarity: LEGENDARY
  applicable-items: [BOOTS]
  conflicts: []

  triggers:
    - type: ON_MOVE
      chance: 100.0
      cooldown: 0.0
      effect:
        - type: MOVEMENT_CONTROL
          mode: SURFACE_HOLD
          surfaces: [LAVA, WATER]
          axis: Y
          hold-value: 0
          target: "@Victim"

    - type: FIRE
      chance: 100.0
      cooldown: 0.0
      effect:
        - type: CANCEL_EVENT
          target: "@Victim"
```

## 3. Lifesteal

```yaml
lifesteal:
  id: lifesteal
  display-name: "&4Lifesteal"
  max-level: 5
  rarity: LEGENDARY
  applicable-items: [SWORD, AXE]
  conflicts: []

  triggers:
    - type: ON_HIT_PLAYER
      chance: 100.0
      cooldown: 0.0
      effect:
        - type: HEAL
          mode: PERCENT_DAMAGE_DEALT
          base: 3.0
          per-level: 1.0
          target: "@Attacker"
```

Level 1 = 3% damage event, level 5 = 7%.

## 4. Magnet khoáng sản

```yaml
ore-magnet:
  id: ore-magnet
  display-name: "&bOre Magnet"
  max-level: 3
  rarity: EPIC
  applicable-items: [PICKAXE]
  conflicts: []

  triggers:
    - type: PASSIVE_TICK
      chance: 100.0
      cooldown: 0.0
      effect:
        - type: PULL_NEARBY_ITEMS
          radius: 8
          materials:
            - RAW_IRON
            - RAW_GOLD
            - RAW_COPPER
            - DIAMOND
            - EMERALD
            - LAPIS_LAZULI
            - COAL
          pull-speed: 0.35
          target: "@Attacker"
```

`PASSIVE_TICK` scan nhiều slot, nhưng target `@Attacker` trong passive context chính là owner player.

## 5. Elytra Impact

```yaml
elytra-impact:
  id: elytra-impact
  display-name: "&dElytra Impact"
  max-level: 3
  rarity: LEGENDARY
  applicable-items: [ELYTRA]
  conflicts: []

  triggers:
    - type: FALL_DAMAGE
      chance: 100.0
      cooldown: 3.0
      conditions: "%attacker_is_gliding% == true : %allow%"
      effect:
        - type: EXPLOSION
          power-base: 1.0
          power-scale-by: attacker_fall_speed
          power-scale-factor: 0.75
          break-blocks: false
          set-fire: false
          target: "@Attacker"
        - type: CANCEL_EVENT
          target: "@Attacker"
```

> Với `FALL_DAMAGE`, context attacker được set thành player nhận fall damage nên placeholder `attacker_*` dùng được theo implementation hiện tại.

## 6. Extend Combat Victim

```yaml
combat-lock:
  id: combat-lock
  display-name: "&cCombat Lock"
  max-level: 1
  rarity: LEGENDARY
  applicable-items: [SWORD]
  conflicts: []

  triggers:
    - type: ON_HIT_PLAYER
      chance: 100.0
      cooldown: 0.0
      effect:
        - type: EXTEND_COMBAT_TAG
          extra-seconds: 8
          target: "@Victim"
```

Xem [[CelestCombat-Integration]].


## 7. Spring Step

```yaml
spring-step:
  id: spring-step
  display-name: "&aSpring Step"
  max-level: 1
  rarity: RARE
  applicable-items: [BOOTS]
  conflicts: []

  triggers:
    - type: JUMP
      chance: 30.0
      cooldown: 3.0
      effect:
        - type: MOVEMENT_CONTROL
          mode: IMPULSE
          offset: { x: 0, y: 2.0, z: 0 }
          target: "@Victim"
```
