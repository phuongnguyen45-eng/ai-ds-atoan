# Component Detail — Foundation
> Icon, Divider, Empty

---

## Icon

**defaultVariantKey:** `8465579373703d4fee3b2f232cb76f84554728cd`
**componentSetKey:** `0faab90bfa965d70faaf4da7c035f714d812f6de`

**Icon Component Set key:** `0faab90bfa965d70faaf4da7c035f714d812f6de`
**Default source key (chưa swap):** `1445:52180`

**Props:**
| Key | Type | Default |
|---|---|---|
| `source#615:0` | INSTANCE_SWAP | 1445:52180 |
| `size` | VARIANT | 24 |

**size:** `16`, `20`, `24`, `28`, `32`, `40`, `48`, `56`

**Full flow swap icon:**
```js
// 1. Import Icon wrapper với size
const iconComp = await figma.importComponentByKeyAsync("8465579373703d4fee3b2f232cb76f84554728cd");
const iconInst = iconComp.createInstance();
iconInst.setProperties({ "size": "24" });

// 2. Import icon source (tra key trong asset-registry.md)
const sourceComp = await figma.importComponentByKeyAsync("{iconSourceKey}");

// 3. Swap — KHÔNG dùng setProperties cho INSTANCE_SWAP
const swapSlot = iconInst.findOne(n => n.type === "INSTANCE");
swapSlot.swapComponent(sourceComp);

// 4. Rebind fill sau swap
const colorV = await figma.variables.importVariableByKeyAsync(
  "c911d0a3ce09c0ba43ba1d5e9d2d24505eef546c" // colors/text/default
);
swapSlot.findAll(n => n.type === "VECTOR" || n.type === "BOOLEAN_OPERATION").forEach(v => {
  if (v.fills?.[0]?.type === "SOLID")
    v.fills = [figma.variables.setBoundVariableForPaint({...v.fills[0]}, "color", colorV)];
});
```

**Color context:**
```
Icon trong button primary/secondary → Colors/black_01 (white)
Icon trên nền trắng → colors/text/default
Icon active/brand → colors/primary
Icon hint/disabled → colors/text/hint
```

**ICON VERIFY SWEEP — chạy sau khi build xong:**
```js
const iconSetKey      = "0faab90bfa965d70faaf4da7c035f714d812f6de";
const defaultSrcKey   = "1445:52180";
const iconInsts = screen.findAll(n =>
  n.type === "INSTANCE" && n.mainComponent?.parent?.key === iconSetKey
);
const issues = [];
for (const inst of iconInsts) {
  const slot = inst.findOne(n => n.type === "INSTANCE");
  if (!slot) { issues.push({ id: inst.id, issue: "no slot" }); continue; }
  if (slot.mainComponent?.key === defaultSrcKey)
    issues.push({ id: inst.id, issue: "not swapped" });
  const unbound = slot.findAll(n => n.type === "VECTOR" || n.type === "BOOLEAN_OPERATION")
    .filter(v => v.fills?.[0]?.type === "SOLID" && !v.fills[0].boundVariables?.color);
  if (unbound.length) issues.push({ id: inst.id, issue: `${unbound.length} fills unbound` });
}
return { total: iconInsts.length, issues };
```

**validCombinations:** `size=16/20/24/28/32/40/48/56`

---

## Divider

**defaultVariantKey:** `2aa49d0632a3c05a1fd6fe62f65bdb7ef8a6ad6f`
**componentSetKey:** `ce484e341da2f1d9ed3287090ee317b39c744a0d`

**Props:**
| Key | Type | Default |
|---|---|---|
| `type` | VARIANT | default |
| `useMargin` | VARIANT | false |

**type:** `default` = solid line | `dash` = dashed line
**useMargin:** `true` = có margin ngang (Spacing/M) | `false` = full width

> Không có TEXT hay INSTANCE_SWAP. `setProperties()` là đủ.

**⚠️ importComponentByKeyAsync có thể null — dùng fallback:**
```js
let comp = await figma.importComponentByKeyAsync("2aa49d0632a3c05a1fd6fe62f65bdb7ef8a6ad6f");
if (!comp) {
  const set = await figma.importComponentSetByKeyAsync("ce484e341da2f1d9ed3287090ee317b39c744a0d");
  comp = set.children.find(c => c.name === "type=default, useMargin=false");
}
const inst = comp.createInstance();
inst.setProperties({ "type": "default", "useMargin": "false" });
```

**validCombinations:**
- `type=default/dash` × `useMargin=true/false`

---

## Empty

**defaultVariantKey:** `6839027d9f50918ac1020873acf8c3e5d0fa7979`
**componentSetKey:** `47941dceaa1fe31966f2571233e80d535932bfa2`

**Dùng khi:** Empty state khi không có data (list rỗng, no result, error state màn hình)

**type guide:**
| type | Dùng cho |
|---|---|
| `dataEmpty` | Danh sách rỗng (lịch sử trống, không có kết quả) |
| `notFound` | 404, tìm kiếm không có kết quả |
| `systemError` | Lỗi hệ thống (500, server down) |
| `timeout` | Request timeout, mất kết nối |
| `disconnect` | Mất internet |
| `notification` | Chưa có thông báo |
| `account` | Profile chưa setup |
| `location` | Cần cho phép vị trí |
| `directory` | Folder/directory rỗng |
| `file` | File không tồn tại |
| `picture` | Chưa có ảnh |
| `merchant` | Chưa có cửa hàng |
| `ticket` | Chưa có vé/đơn |
| `missing` | Dữ liệu bị thiếu |
| `missingInfo` | Thông tin chưa đầy đủ |
| `maintenance` | Đang bảo trì |
| `comingSoon` | Tính năng sắp ra mắt |
| `logo` | Logo placeholder |
| `comment` | Chưa có bình luận |

**Props:**
| Key | Type | Default |
|---|---|---|
| `type` | VARIANT | directory |

> Control qua VARIANT `type`. `setProperties()` là đủ.

```js
inst.setProperties({ "type": "dataEmpty" });
```

**validCombinations:** `type=account/comment/dataEmpty/directory/disconnect/file/location/logo/merchant/missing/missingInfo/notFound/notification/systemError/ticket/timeout/comingSoon/maintenance/picture`
