# ZennezEnchantments Wiki

**Phiên bản tài liệu:** Phase 3 / plugin `1.3.1`  
**Server target:** Paper `1.21.11`  
**Java:** 21  
**Folia:** hỗ trợ scheduler model của Folia/Paper  
**Tích hợp tùy chọn:** Vault, CelestCombat, CelestCombatPro

ZennezEnchantments là engine custom enchant cấu hình bằng YAML. Enchant được lưu trong PDC của item, có sách custom enchant, shop GUI, bán sách, Tinkerer, trigger/effect/condition và hỗ trợ multi-trigger.

## Bắt đầu nhanh

1. Cài plugin vào `plugins/`.
2. Nếu dùng tiền, cài `Vault` và một economy provider.
3. Start server để tạo:
   - `plugins/ZennezEnchantments/config.yml`
   - `plugins/ZennezEnchantments/enchantments.yml`
   - `plugins/ZennezEnchantments/messages.yml`
4. Tạo/sửa enchant trong `enchantments.yml`.
5. Chạy `/ze reload`.
6. Dùng `/ze givebook <player> <id> [level]` để test.

## Trang Wiki

- [[Installation]]
- [[Commands-and-Permissions]]
- [[GUI-Shop-and-Books]]
- [[Enchant-Configuration]]
- [[Item-Modifiers]]
- [[Triggers]]
- [[Effects]]
- [[Targets-and-Conditions]]
- [[Phase-2-Multi-Trigger-and-Charge]]
- [[Examples]]
- [[CelestCombat-Integration]]
- [[Config-Reference]]
- [[Folia-and-Paper]]
- [[Troubleshooting]]

## Mẫu enchant tối thiểu

```yaml
fire-strike:
  id: fire-strike
  display-name: "&cFire Strike"
  description: "Đốt cháy mục tiêu"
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
```

> Phase 2 ưu tiên `triggers:`. Format Phase 1 `trigger:` + `effect:` vẫn được đọc để giữ tương thích.
