# Component Detail — Action
> Button, IconButton, FloatingButton, Swipe, Uploader

---

## Button

**defaultVariantKey:** `8896d46f5db1e82d5202b49e829493275ad7fd9b`
**componentSetKey:** `4213f9ec6b1af90692c9fa0ae68ed2b4ed3bc062`

**Type guide:**
| type | Dùng khi | Visual |
|---|---|---|
| `primary` | CTA quan trọng nhất | Pink fill, white text |
| `secondary` | CTA phụ cùng level | White fill, pink border+text |
| `outline` | Action ít prominent | Transparent, gray border |
| `tonal` | Action nhẹ | Pink tint bg |
| `text` | Text link, inline action | Transparent, pink text |
| `danger` | Xóa, hủy không hoàn tác | Red |
| `disabled` | Không tương tác | Gray |

**Size guide:**
| size | Height | Dùng cho |
|---|---|---|
| `large` | 56px | CTA chính cuối màn |
| `medium` | 48px | Action trong card |
| `small` | 40px | Compact area |

**Props:**
| Key | Type | Default |
|---|---|---|
| `iconLeft#1345:0` | BOOLEAN | False |
| `iconRight#1345:22` | BOOLEAN | False |
| `label#1408:0` | TEXT | Label |
| `loading#3005:97` | BOOLEAN | False |
| `size` | VARIANT | large |
| `type` | VARIANT | primary |

**⚠️ SPLIT setProperties — bắt buộc:**
```js
// Step 1 — variants trước
inst.setProperties({ "size": "large", "type": "primary" });
// Step 2 — booleans sau
const iLk = Object.keys(inst.componentProperties).find(k => k.startsWith("iconLeft"));
const iRk = Object.keys(inst.componentProperties).find(k => k.startsWith("iconRight"));
const b = {};
if (iLk) b[iLk] = false;
if (iRk) b[iRk] = false;
if (Object.keys(b).length) inst.setProperties(b);
// Step 3 — text
const label = inst.findOne(n => n.name === "label" && n.type === "TEXT");
await figma.loadFontAsync(label.fontName);
label.characters = "Xác nhận";
```

**Icon swap:**
```js
const iconL    = inst.findOne(n => n.name === "iconLeft" && n.type === "INSTANCE");
const swapSlot = iconL.findOne(n => n.type === "INSTANCE"); // tầng 2
swapSlot.swapComponent(targetComp);
// Rebind fill sau swap
const colorV = await figma.variables.importVariableByKeyAsync("48bb0f3fad578a37ba43574610975f47626daf1e"); // white
swapSlot.findAll(n => n.type === "VECTOR").forEach(v => {
  if (v.fills?.[0]?.type === "SOLID")
    v.fills = [figma.variables.setBoundVariableForPaint({...v.fills[0]}, "color", colorV)];
});
```

**validCombinations:** `size=large/medium/small` × `type=primary/tonal/outline/secondary/text/disabled/danger`

---

## IconButton

**defaultVariantKey:** `dfbd7ad3f75bdf89ef3dd1b2d6e76d875bf5a592`
**componentSetKey:** `6282426409898a8f5bcf147ea5f6bf33f1e208d6`

**Type guide:** Giống Button nhưng icon-only — `primary/secondary/outline/tonal/textLink/disabled/danger`

**Props:**
| Key | Type | Default |
|---|---|---|
| `size` | VARIANT | large |
| `type` | VARIANT | primary |

**⚠️ Icon swap 2 tầng:**
```js
// WRONG — lấy wrapper, không có hiệu lực
const slot = inst.findOne(n => n.type === "INSTANCE");
// CORRECT — vào đúng tầng 2
const iconWrapper = inst.findOne(n => n.name === "icon" && n.type === "INSTANCE");
const sourceSlot  = iconWrapper.findOne(n => n.type === "INSTANCE");
sourceSlot.swapComponent(targetComp);
```

**validCombinations:** `size=large/medium` × `type=primary/tonal/outline/secondary/textLink/disabled/danger`

---

## FloatingButton

**defaultVariantKey:** `861881fe545d4083c8195e310ae875320afdfd80`
**componentSetKey:** `7510841465fe0d70c3baf4b9290b1b8f95183163`

**Dùng khi:** FAB nổi trên màn (action chính global, không thuộc flow)
**KHÔNG dùng khi:** Action trong flow → dùng Button

**Props:**
| Key | Type | Default |
|---|---|---|
| `label#570:0` | TEXT | Button |
| `iconSwap#1408:81` | INSTANCE_SWAP | 1345:4367 |
| `size` | VARIANT | large |
| `state` | VARIANT | default |

**state:** `default` = hiện label + icon, `scroll` = thu nhỏ chỉ còn icon

**⚠️ Positioning:**
```js
inst.layoutPositioning = "ABSOLUTE";
// Append cuối cùng vào screen frame (z-order trên cùng)
screenFrame.appendChild(inst);
inst.x = screenFrame.width - inst.width - 16;
inst.y = screenFrame.height - inst.height - 16 - bottomTabHeight;
```

**Icon swap:**
```js
const swapTarget = inst.findOne(n => n.name === "default" && n.type === "INSTANCE");
swapTarget.swapComponent(newComp);
```

**validCombinations:** `size=large/small` × `state=default/scroll`

---

## Swipe

**defaultVariantKey:** `4ea325912265af80aa8e54a01b465ee8d6c34232`
**componentSetKey:** `b8cd43c8c24c68818a81279952e26b684155b9b2`

**Dùng khi:** Swipe để reveal action (xóa item, archive)
**KHÔNG dùng khi:** Confirm action nguy hiểm quan trọng → dùng Popup

**Props:**
| Key | Type | Default |
|---|---|---|
| `showSwipeItem1#597:0` | BOOLEAN | True |
| `showSwipeItem2#597:3` | BOOLEAN | True |
| `type` | VARIANT | onSwipeableLeftOpen |

**type:** `onSwipeableLeftOpen` = vuốt sang phải để lộ action bên trái, `onSwipeableRightOpen` = ngược lại

**Layer walk:**
```js
const swipeLabel = inst.findOne(n => n.name === "label" && n.parent?.name === "swipeItem");
const listTitle  = inst.findOne(n => n.name === "title" && n.type === "TEXT");
const listDesc   = inst.findOne(n => n.name === "Description" && n.type === "TEXT");
```

**validCombinations:** `type=onSwipeableLeftOpen`, `type=onSwipeableRightOpen`

---

## Uploader

**defaultVariantKey:** `24cabfeca320238739a71ec01214ed06beb60ac9`
**componentSetKey:** `ffaec0948a971fc1115127261967d65b8f80f831`

**Dùng khi:** Upload ảnh/file từ user (KYC, avatar, đính kèm)

**State guide:**
| state | Khi nào |
|---|---|
| `default` | Chưa upload |
| `uploading` | Đang upload (loading) |
| `uploaded` | Upload thành công, có preview |
| `fail` | Upload thất bại |
| `disabled` | Không cho upload |

**Props:**
| Key | Type | Default |
|---|---|---|
| `loading#423:30` | BOOLEAN | True |
| `label#1418:290` | TEXT | Thêm hình |
| `state` | VARIANT | default |

**Layer walk:**
```js
const label      = inst.findOne(n => n.name === "label" && n.type === "TEXT");
const swapTarget = inst.findOne(n => n.name === "navigation/plus" && n.type === "INSTANCE");
```

**validCombinations:** `state=default/uploading/uploaded/fail/disabled`
