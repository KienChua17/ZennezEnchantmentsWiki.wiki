# config.yml Reference

```yaml
general:
  passive-interval-ticks: 20
  save-debug-context: false
```

## general.passive-interval-ticks

Chu kỳ `PASSIVE_TICK`, đơn vị tick.

```text
20 ticks ≈ 1 giây
```

Mỗi player có EntityScheduler task riêng.

---

```yaml
economy:
  require-vault-for-money-costs: true
```

Xem [[GUI-Shop-and-Books]].

---

```yaml
shop:
  title: "&8Zennez Enchantments"
  category-title: "&8Chọn loại vật phẩm"
  rarity-title: "&8Chọn độ hiếm"
  list-title: "&8Enchant Shop"
  level-title: "&8Chọn cấp enchant"
  sell-title: "&8Bán sách enchant"
  tinkerer-title: "&8Tinkerer - Đổi sách lấy XP"
  page-size: 45
  buy-price-multiplier-per-level: 1.0
  sell-price-multiplier-per-level: 1.0
  tinkerer-xp-multiplier-per-level: 1.0
```

## Categories mặc định

```yaml
categories:
  ALL:
    icon: CHEST
    name: "&fTất cả"
    match: [ALL]
  SWORD:
    icon: DIAMOND_SWORD
    name: "&cKiếm"
    match: [SWORD]
  AXE:
    icon: DIAMOND_AXE
    name: "&6Rìu"
    match: [AXE]
  PICKAXE:
    icon: DIAMOND_PICKAXE
    name: "&bCuốc"
    match: [PICKAXE]
  BOW:
    icon: BOW
    name: "&aCung / Nỏ"
    match: [BOW, CROSSBOW]
  ARMOR:
    icon: DIAMOND_CHESTPLATE
    name: "&9Giáp"
    match: [ARMOR, HELMET, CHESTPLATE, LEGGINGS, BOOTS]
  ELYTRA:
    icon: ELYTRA
    name: "&dElytra"
    match: [ELYTRA]
  OTHER:
    icon: BOOK
    name: "&eKhác"
    match: [TRIDENT, MACE, SHIELD, FISHING_ROD, TOOL, WEAPON]
```

---

```yaml
obtaining:
  enchanting-table-roll-chance: 8.0
  villager-trade-roll-chance: 5.0
  villager-emerald-min: 8
  villager-emerald-max: 32
```

Enchant chỉ được đưa vào pool tương ứng nếu enchant có:

```yaml
economy:
  obtaining:
    enchanting-table: true
    villager-trade: true
```

---

```yaml
integrations:
  celestcombat:
    allow-self-tag-command-fallback: false
```

Xem [[CelestCombat-Integration]].

## messages.yml

Toàn bộ message user-facing nằm trong `messages.yml`, ví dụ:

```yaml
prefix: "&8[&cZennezEnchantments&8] &r"
no-permission: "&cBạn không có quyền dùng lệnh này."
applied: "&aĐã ép &r%enchant% &7Lv.%level% &avào vật phẩm."
```
