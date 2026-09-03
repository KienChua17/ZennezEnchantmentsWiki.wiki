# GUI, Shop & Books

## Luồng Shop

Shop được phân theo:

1. **Category item**
2. **Rarity**
3. **Enchant**
4. **Level**

Các category nằm trong `config.yml -> shop.categories`.

## Giá mua

Công thức hiện tại:

```text
buy price = economy.buy-price × level × shop.buy-price-multiplier-per-level
```

Ví dụ:

```yaml
economy:
  buy-price: 10000.0
```

và:

```yaml
shop:
  buy-price-multiplier-per-level: 1.0
```

thì sách Lv.3 có giá:

```text
10000 × 3 × 1.0 = 30000
```

## Bán sách

Mở:

```text
/ze sell
```

Giá:

```text
sell value = economy.sell-price × book-level × shop.sell-price-multiplier-per-level
```

## Tinkerer

Mở:

```text
/ze tinkerer
```

XP nhận:

```text
XP = tinkerer-xp × book-level × tinkerer multiplier
```

Nếu stack nhiều sách, giá trị nhân theo số lượng stack.

## Ép sách lên item

Kéo custom enchant book đang ở cursor lên item trong **PlayerInventory**.

Plugin kiểm tra:

- item có đúng `applicable-items`;
- conflict hai chiều;
- `min-player-level`;
- XP cost;
- Vault money cost nếu có;
- max level.

## Quy tắc level

- Item chưa có enchant → nhận level của sách.
- Item level bằng sách → tăng 1 level, không vượt `max-level`.
- Sách level cao hơn item → item lên level sách.
- Sách thấp hơn item → không làm tụt level; nếu không tạo level mới thì báo max/no-upgrade.

## Chi phí ép

```text
XP levels = requirements.cost-per-level.xp-levels × newLevel
Money     = requirements.cost-per-level.money     × newLevel
```

`newLevel` là level sau khi ghép, không phải level cũ.

## Vault không có thì sao?

`config.yml`:

```yaml
economy:
  require-vault-for-money-costs: true
```

- `true`: enchant/shop cần tiền sẽ từ chối nếu Vault/economy không khả dụng.
- `false`: phần money bị bỏ qua khi Vault không có.

## Bảo vệ GUI

GUI ZennezEnchantments dùng holder riêng và khóa thao tác item GUI. Sell/Tinkerer chỉ xử lý custom enchant book hợp lệ; thao tác confirm có transaction guard trong listener để giảm nguy cơ dupe/mất item.
