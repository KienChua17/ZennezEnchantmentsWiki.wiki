# Item Modifiers

`item-modifiers:` là thuộc tính **cố định của item**, nằm ngang hàng với `triggers:`. Nó không có `chance` hay `cooldown`.

## Ví dụ

```yaml
totem-stacker:
  id: totem-stacker
  display-name: "&eStacked Totem"
  description: "Cho phép Totem stack tối đa %max_stack%, không thể bỏ vào container"
  max-level: 1
  rarity: LEGENDARY
  applicable-items: [TOTEM_OF_UNDYING]
  conflicts: []

  item-modifiers:
    max-stack-size: 3
    block-container-storage: true
```

Enchant chỉ có `item-modifiers` **không bắt buộc phải có `trigger:` hoặc `triggers:`**.

## max-stack-size

```yaml
item-modifiers:
  max-stack-size: 3
```

- Range hợp lệ: `1..99`.
- Khi ép enchant thành công, plugin set max stack trực tiếp lên `ItemMeta`.
- Khi item bị rewrite enchant, modifier được tính lại từ toàn bộ enchant đang có.
- Nếu nhiều enchant cùng định nghĩa `max-stack-size`, **giá trị nhỏ nhất thắng** để không enchant khác vô tình nới giới hạn.
- Khi enchant max-stack cuối cùng bị gỡ, Zennez khôi phục max-stack override cũ của item (nếu item đã có từ plugin khác); nếu trước đó không có override thì clear về default của Material.

Paper 1.21.x giới hạn custom max stack trong khoảng `1..99`.

### Placeholder description

```text
%max_stack%
```

được thay bằng giá trị `max-stack-size` trên custom enchant book.

## block-container-storage

```yaml
item-modifiers:
  block-container-storage: true
```

Nếu item có ít nhất một custom enchant bật flag này, item chỉ được lưu trong `PlayerInventory`.

Bị chặn khi đích là inventory khác PlayerInventory, ví dụ:

- Chest / Trapped Chest
- Ender Chest
- Barrel
- Shulker Box
- Hopper / Hopper Minecart
- Dropper / Dispenser
- Furnace / Blast Furnace / Smoker
- Brewing Stand
- Anvil / Smithing / Grindstone / Crafting grid
- Merchant inventory
- GUI/container của plugin như `/pv`, AxVault, vault custom...

Listener không hard-code tên container/plugin. Nó kiểm tra **inventory đích có phải `PlayerInventory` hay không**.

### Các đường di chuyển được bảo vệ

- `InventoryClickEvent`
  - đặt cursor vào container;
  - shift-click PlayerInventory → container;
  - hotbar number-key swap;
  - offhand swap;
- `InventoryDragEvent`
- `InventoryMoveItemEvent`
- `InventoryPickupItemEvent` để chặn hopper/hopper minecart nhặt item restricted từ mặt đất.

### Vẫn được phép

- giữ item trong inventory player;
- đổi slot/hotbar/offhand trong PlayerInventory;
- quăng item xuống đất;
- player khác nhặt item lên;
- lấy item restricted đã lỡ tồn tại trong container **ra ngoài** về player inventory/cursor.

> API không thể ngăn một plugin bên thứ ba cố tình bypass Bukkit inventory events và ghi thẳng ItemStack vào database riêng của nó. Với GUI `/pv` thông thường, thao tác click/drag vào GUI vẫn bị chặn.
