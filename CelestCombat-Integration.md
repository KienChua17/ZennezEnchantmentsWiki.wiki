# CelestCombat Integration

`EXTEND_COMBAT_TAG` là integration tùy chọn.

Plugin khai báo:

```yaml
softdepend: [Vault, CelestCombat, CelestCombatPro]
```

Không cài CelestCombat thì ZennezEnchantments vẫn load bình thường.

## Mục tiêu thiết kế

Kéo dài combat tag **chỉ của victim**, không refresh attacker.

```yaml
- type: EXTEND_COMBAT_TAG
  extra-seconds: 8
  target: "@Victim"
```

Effect executor cố ý bỏ qua target khác `@Victim`.

## Thứ tự bridge hiện tại

1. Tìm plugin `CelestCombat`.
2. Nếu không thấy đúng tên, tìm plugin có name chứa `celestcombat`.
3. Thử CelestCombat Pro API class:
   `com.shyamstudio.celestCombatPro.api.CelestCombatAPI`
4. Nếu API trả `getPlayersInCombat()` map, bridge chỉ cộng expiry timestamp của UUID victim.
5. Nếu không có, reflection tìm các method one-way như:
   - `extendCombatTag`
   - `extendCombatTime`
   - `addCombatTime`
   - `addCombatTagTime`
   - `extendTag`
   - `addTagTime`
6. Nếu chỉ có getter/setter time, bridge thử đọc remaining rồi set `remaining + extra`.
7. Cuối cùng chỉ khi admin chủ động bật fallback mới chạy self-tag command.

## Fallback command

Mặc định:

```yaml
integrations:
  celestcombat:
    allow-self-tag-command-fallback: false
```

Nếu `false`, plugin **không** dùng `/cc tag` khi không xác định được API one-way.

Nếu bạn đã test fork của mình và chắc chắn:

```text
/cc tag Victim Victim
```

không gây side effect, mới bật:

```yaml
allow-self-tag-command-fallback: true
```

## Khuyến nghị

Production nên giữ fallback `false` trừ khi đã test đúng build CelestCombat đang chạy.
