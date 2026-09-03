# Lệnh & Permission

Ba alias chính cùng mở hệ thống ZennezEnchantments:

```text
/ze
/ce
/customenchant
```

## Lệnh player

| Lệnh | Chức năng | Permission |
|---|---|---|
| `/ze` | Mở shop | `zennezenchantments.shop` |
| `/ze shop` | Mở shop | `zennezenchantments.shop` |
| `/ze sell` | Mở GUI bán sách | `zennezenchantments.sell` |
| `/ze tinkerer` | Đổi sách lấy XP | `zennezenchantments.tinkerer` |
| `/ze tinker` | Alias Tinkerer | `zennezenchantments.tinkerer` |
| `/ze help` | Xem trợ giúp | không yêu cầu admin |

## Lệnh admin

| Lệnh | Chức năng |
|---|---|
| `/ze reload` | Reload plugin config/enchant |
| `/ze givebook <player> <id> [level]` | Give custom enchant book |
| `/ze enchant <id> [level]` | Gắn enchant trực tiếp vào item main hand |

Permission admin:

```text
zennezenchantments.admin
```

## Permission mặc định

```yaml
zennezenchantments.use:
  default: true
zennezenchantments.shop:
  default: true
zennezenchantments.sell:
  default: true
zennezenchantments.tinkerer:
  default: true
zennezenchantments.admin:
  default: op
```

## Tab complete

Tab complete hỗ trợ:

- subcommand;
- player online cho `givebook`;
- enchant ID từ registry;
- level từ `1` tới đúng `max-level`.

Ví dụ enchant max level 3:

```text
/ze givebook Player fire-strike <TAB>
1 2 3
```
