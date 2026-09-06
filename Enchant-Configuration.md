# Cấu hình một Enchant

Mỗi enchant là một block trong `enchantments.yml`.

## Mẫu đầy đủ

```yaml
fire-strike:
  id: fire-strike
  display-name: "&cFire Strike"
  description: "Có %chance%% đốt cháy mục tiêu"
  max-level: 3
  rarity: EPIC
  applicable-items: [SWORD, AXE]
  conflicts: [ice-strike, frost-touch]

  requirements:
    min-player-level: 20
    cost-per-level:
      xp-levels: 5
      money: 2000.0

  economy:
    show-in-shop: true
    buy-price: 10000.0
    sell-price: 2500.0
    tinkerer-xp: 250
    obtaining:
      enchanting-table: true
      villager-trade: true

  triggers:
    - type: ON_HIT_PLAYER
      chance: 30.0
      cooldown: 2.0
      effect:
        - type: IGNITE
          duration-per-level: 60
          target: "@Victim"
```

## ID

```yaml
id: fire-strike
```

ID được normalize lowercase khi load. Nên dùng:

- chữ thường;
- số;
- dấu `-` hoặc `_`;
- không đổi ID sau khi đã phát item ra production nếu không có migration.

## Rarity

Hỗ trợ:

```text
COMMON
RARE
EPIC
LEGENDARY
```

Nếu rarity sai/không có, loader fallback `COMMON`.

## Applicable Items

Có thể dùng Material cụ thể:

```yaml
applicable-items: [DIAMOND_SWORD, NETHERITE_SWORD]
```

Hoặc group:

```text
ALL
SWORD
AXE
PICKAXE
SHOVEL
HOE
HELMET
CHESTPLATE
LEGGINGS
BOOTS
ARMOR
BOW
CROSSBOW
TRIDENT
MACE
SHIELD
ELYTRA
FISHING_ROD
TOOL
WEAPON
```

`TOOL` hiện gồm axe/pickaxe/shovel/hoe/shears/fishing rod.  
`WEAPON` hiện gồm sword/axe/bow/crossbow/trident/mace.

## Conflicts

```yaml
conflicts: [ice-strike, frost-touch]
```

Khi ép sách, plugin kiểm tra **cả hai chiều**:

- enchant mới khai báo conflict với enchant đang có;
- enchant đang có khai báo conflict với enchant mới.

## Requirements

```yaml
requirements:
  min-player-level: 20
  cost-per-level:
    xp-levels: 5
    money: 2000.0
```

Chi phí thực tế nhân với **new level** sau khi ghép.

## Economy

```yaml
economy:
  show-in-shop: true
  buy-price: 10000.0
  sell-price: 2500.0
  tinkerer-xp: 250
  obtaining:
    enchanting-table: true
    villager-trade: true
```


## show-in-shop

```yaml
economy:
  show-in-shop: false
  buy-price: 15000.0
```

Mặc định `true`. `false` chỉ ẩn enchant khỏi `/ze shop`, `/ce`, `/customenchant`; không vô hiệu enchant và không loại nó khỏi Enchanting Table, Villager, event/custom give hoặc `/ze givebook`.

## Item Modifiers

`item-modifiers:` nằm ngang hàng với `triggers:` và không cần sự kiện kích hoạt.

```yaml
item-modifiers:
  max-stack-size: 3
  max-total-in-inventory: 9
  block-container-storage: true
  soulbound: false
```

Nếu enchant chỉ có `item-modifiers`, có thể bỏ hoàn toàn `trigger:` / `triggers:`. Xem [[Item-Modifiers]].

## Root format

Loader chấp nhận cả:

```yaml
fire-strike:
  ...
```

và:

```yaml
enchantments:
  fire-strike:
    ...
```

## Backward compatibility Phase 1

Vẫn hợp lệ:

```yaml
trigger:
  type: ON_HIT_PLAYER
  chance: 100.0
  cooldown: 0.0

effect:
  - type: DAMAGE
    base: 1.0
    target: "@Victim"
```

Nhưng enchant mới nên dùng `triggers:`.
