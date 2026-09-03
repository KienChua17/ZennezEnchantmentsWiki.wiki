# Paper / Folia

## Target

Source Phase 2 hiện khai báo:

```yaml
api-version: '1.21.11'
folia-supported: true
```

Maven target Java 21 / Paper 1.21.11.

## Scheduler model

Plugin tránh dùng BukkitScheduler chung cho entity effect.

### Entity target

Effect được schedule bằng:

```text
entity.getScheduler()
```

### Location/block target

Dùng:

```text
Bukkit.getRegionScheduler()
```

### Console command/global action

Dùng:

```text
Bukkit.getGlobalRegionScheduler()
```

### Passive per-player

Mỗi player dùng EntityScheduler `runAtFixedRate`.

## Thread-safe state

- Registry reload dùng snapshot map bất biến.
- Cooldown manager dùng concurrent storage.
- Charge manager dùng `ConcurrentHashMap`.

## Lưu ý effect cross-region

`@AllPlayers` resolve nhiều player và từng effect entity được schedule lại trên scheduler của entity tương ứng.

`PULL_NEARBY_ITEMS` schedule thay đổi velocity cho từng dropped Item bằng scheduler riêng của item.
