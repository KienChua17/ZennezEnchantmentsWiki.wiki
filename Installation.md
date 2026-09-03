# Cài đặt

## Yêu cầu

- Paper `1.21.11`
- Java 21
- Vault chỉ cần khi enchant/shop có dùng tiền
- Một economy provider tương thích Vault nếu dùng money
- CelestCombat/CelestCombatPro chỉ cần khi dùng `EXTEND_COMBAT_TAG`

## Cài plugin

Đặt jar vào:

```text
plugins/ZennezEnchantments.jar
```

Start server một lần. Plugin tạo các file cấu hình trong:

```text
plugins/ZennezEnchantments/
├─ config.yml
├─ enchantments.yml
└─ messages.yml
```

## Reload

Sau khi sửa config/enchant:

```text
/ze reload
```

Reload sẽ:

- reload `config.yml`;
- reload `messages.yml`;
- reload `enchantments.yml`;
- hook lại Vault;
- xóa cooldown hiện tại;
- **xóa toàn bộ charge đang giữ trong RAM**;
- restart `PASSIVE_TICK`.

Charge Phase 2 hiện là dữ liệu runtime, **không persist qua `/ze reload` hoặc restart server**.

## Test nhanh

```text
/ze givebook TenPlayer fire-strike 1
```

Sau đó kéo sách custom enchant lên item phù hợp trong inventory player.
