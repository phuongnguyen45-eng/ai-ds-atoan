# Component Detail — Display
> Avatar, Badge, BadgeDot, BadgeRibbon, Chip, Tag, TitleCard, TitleSection, Information, TrustBanner, Collapse, Logo, Rating

---

## Avatar

**defaultVariantKey:** `afcc4511ca60a539f233bc4097773c38c4ceb240`
**componentSetKey:** `e82daf0e5801608b02e24fa5ebe63e89ed04a77b`

**Props:**
| Key | Type | Default |
|---|---|---|
| `showIconMomo#1113:16` | BOOLEAN | False |
| `name#1113:32` | TEXT | AB |
| `showIconSupport#3005:119` | BOOLEAN | False |
| `rounded` | VARIANT | true |
| `size` | VARIANT | 24 |
| `image` | VARIANT | true |
| `showName` | VARIANT | true |

**INSTANCE_SWAP slots (ảnh thật):**
| Dùng size | Prop key |
|---|---|
| size=24, rounded=true | `Circle/24px#1412:0` |
| size=32, rounded=true | `Circle/32px#1412:111` |
| size=40, rounded=true | `Circle/40px#1412:148` |
| size=56, rounded=true | `Circle/56px#1412:185` |
| size=72, rounded=true | `Circle/72px#1412:222` |
| size=24, rounded=false | `Square/24px#1412:259` |
| size=40, rounded=false | `Square/40px#1412:333` |

**⚠️ Initials KHÔNG set trực tiếp — set qua variant:**
```js
// Step 1 — variants
inst.setProperties({ "rounded": "true", "size": "40", "image": "false", "showName": "false" });
// Step 2 — booleans
inst.setProperties({ "showIconMomo#1113:16": false, "showIconSupport#3005:119": false });
// Badge / MoMo verified
const badgeDot = inst.findOne(n => n.name === "BadgeDot");
const momoIcon = inst.findOne(n => n.name === "momo/icon");
badgeDot.visible = false;
momoIcon.visible = true;
```

**validCombinations:** `rounded=true/false` × `size=24/32/40/48/56/72` × `image=true/false` × `showName=true/false`
(không phải tất cả combo hợp lệ — xem component-registry-v2.md)

---

## Badge

**defaultVariantKey:** `ff3c7d1a6ffd8e942d107cd99e664c556c3a6110`
**componentSetKey:** `43f723bbfc92e230a85f807d7520bf2f405606aa`

**Dùng khi:** Counter số trên icon (thông báo chưa đọc)

**Props:**
| Key | Type | Default |
|---|---|---|
| `label#289:0` | TEXT | 99+ |
| `backgroundColor` | VARIANT | orange |

**⚠️ Label layer name là số "4":**
```js
const label = inst.findOne(n => n.type === "TEXT"); // chỉ có 1 TEXT node
await figma.loadFontAsync(label.fontName);
label.characters = "5";
```

**Positioning (trên icon):**
```js
badge.layoutPositioning = "ABSOLUTE";
parentFrame.appendChild(badge); // append cuối = z-order trên cùng
badge.x = parentFrame.width - badge.width / 2;
badge.y = -badge.height / 2;
```

**validCombinations:** `backgroundColor=orange/red`

---

## BadgeDot

**defaultVariantKey:** `68cd26175a42d2901c61fc8e0061faaa7efd8388`
**componentSetKey:** `aad42a46a3f6f0abb3f7ebdc10b6576d427b40aa`

**Dùng khi:** Chỉ báo có thông báo mới, không cần số

**Props:**
| Key | Type | Default |
|---|---|---|
| `size` | VARIANT | small |

> Không có TEXT. `setProperties()` là đủ. Positioning giống Badge.

**validCombinations:** `size=small/large`

---

## BadgeRibbon

**defaultVariantKey:** `196ae774fb08e8c89f0de47dd218f99b582ed1d4`
**componentSetKey:** `0c18a2797e38f26332fc165e1c77e5ba25f5f28b`

**Dùng khi:** Ribbon góc card ("Mới", "Hot", "Sale")

**Props:**
| Key | Type | Default |
|---|---|---|
| `Label#721:0` | TEXT | Label |
| `isRound` | VARIANT | true |
| `position` | VARIANT | top_left |

**position:** `top_left`, `top_right`, `bottom_left`, `bottom_right`

```js
const label = inst.findOne(n => n.name === "Label" && n.type === "TEXT");
```

**Positioning:**
```js
ribbon.layoutPositioning = "ABSOLUTE";
cardFrame.appendChild(ribbon); // append cuối
ribbon.x = 0; ribbon.y = 0; // top_left
```

**validCombinations:** `isRound=true/false` × `position=top_left/top_right/bottom_left/bottom_right`

---

## Chip

**defaultVariantKey:** `1185362bf4c87b362e14e89ecdd941ae701e6db3`
**componentSetKey:** `c9e26a7f42933fd2db90a506cbdafaabc791394f`

**Dùng khi:** Filter pill interactive (chọn/bỏ chọn)

**Props:**
| Key | Type | Default |
|---|---|---|
| `iconLeft#305:0` | BOOLEAN | True |
| `iconRight#310:0` | BOOLEAN | True |
| `label#722:31` | TEXT | Filter |
| `selected` | VARIANT | false |
| `size` | VARIANT | large |

**⚠️ Label layer tên là "Filter":**
```js
const label = inst.findOne(n => n.name === "Filter" && n.type === "TEXT");
// Icon swap
const iconL    = inst.findOne(n => n.name === "IconLeft" && n.type === "INSTANCE");
const swapSlot = iconL.findOne(n => n.type === "INSTANCE");
swapSlot.swapComponent(targetComp);
```

**⚠️ SPLIT setProperties:**
```js
inst.setProperties({ "selected": "false", "size": "large" });
inst.setProperties({ "iconLeft#305:0": false, "iconRight#310:0": false });
```

**validCombinations:** `selected=false/true` × `size=large/small`

---

## Tag

**defaultVariantKey:** `8e983886a095c09cdf50dbeb41c22d312961f355`
**componentSetKey:** `3fc3bd4783d3fbfa2373bda09611115c17cc2f3c`

**Dùng khi:** Status label readonly (không interactive)

**color guide:**
| color | Visual | Dùng cho |
|---|---|---|
| `default` | Pink | Brand tag, MoMo related |
| `orange` | Orange | Warning status, pending |
| `green` | Green | Success, completed |
| `red` | Red | Error, cancelled, failed |
| `blue` | Blue | Info, interactive link |
| `grey` | Grey | Neutral, inactive |
| `customColor` | Custom | ⚠️ Cần override fill thủ công |

**Props:**
| Key | Type | Default |
|---|---|---|
| `label#722:31` | TEXT | Label |
| `showIcon#722:32` | BOOLEAN | True |
| `color` | VARIANT | default |
| `size` | VARIANT | large |

**⚠️ customColor cần override fill:**
```js
inst.setProperties({ "color": "customColor", "size": "small" });
const colorV = await figma.variables.importVariableByKeyAsync(
  "13ef3b5ac71518899ec491befb672649b645cd07" // Colors/pink_03
);
inst.fills = [figma.variables.setBoundVariableForPaint(
  { type: "SOLID", color: { r:0, g:0, b:0 }, opacity: 1 }, "color", colorV
)];
const label = inst.findOne(n => n.name === "Label" && n.type === "TEXT");
// Icon swap
const iconLayer = inst.findOne(n => n.name === "Icon" && n.type === "INSTANCE");
const swapSlot  = iconLayer.findOne(n => n.type === "INSTANCE");
swapSlot.swapComponent(targetComp);
```

**validCombinations:** `color=default/orange/green/red/blue/grey/customColor` × `size=large/small`

---

## TitleCard

**defaultVariantKey:** `ee0289dc5d7ff6b0600a38fe6012903d95ffd555`
**componentSetKey:** `50154e7266d726215d5a0b57f0d191581d7b07da`

**Dùng khi:** Tiêu đề bên trong Card (max 2 dòng)

**Props:**
| Key | Type | Default |
|---|---|---|
| `title#18:7` | TEXT | Card Title |
| `description#21:23` | TEXT | Mo ta ngan |
| `showDescription#18:5` | BOOLEAN | True |
| `showBadge#1445:62` | BOOLEAN | False |
| `leadingIcon#4553:58` | BOOLEAN | True |
| `showRightAction#6898:0` | BOOLEAN | True |
| `size` | VARIANT | large |
| `type` | VARIANT | textOnly |

**type:** `textOnly`, `withIcon`, `withImage`, `textOnlyNoAction`

```js
const title = inst.findOne(n => n.name === "Card Title" && n.type === "TEXT");
const desc  = inst.findOne(n => n.name === "Desc");
desc.visible = false; // ẩn description
```

**validCombinations:** `size=large/small` × `type=textOnly/withIcon/withImage/textOnlyNoAction`

---

## TitleSection

**defaultVariantKey:** `d4924ce336e2f7757c187f1338815bd05a4f64c8`
**componentSetKey:** `ceb6f7604165249b322a85590e8a9e450de490cb`

**Dùng khi:** Tiêu đề của Section (ngoài card, max 2 dòng)

**Props:**
| Key | Type | Default |
|---|---|---|
| `showDescription#18:5` | BOOLEAN | True |
| `title#18:7` | TEXT | Section Title |
| `description#21:23` | TEXT | Mô tả ngắn |
| `leadingIcon#4553:58` | BOOLEAN | True |
| `showTrailingAction#4560:86` | BOOLEAN | True |
| `showBadge#11028:0` | BOOLEAN | False |
| `size` | VARIANT | large |
| `type` | VARIANT | textOnly |

**type:** `textOnly`, `rightAction` (có CTA bên phải), `trailingIcon`

```js
const title = inst.findOne(n => n.name === "Section Title" && n.type === "TEXT");
const desc  = inst.findOne(n => n.name === "Desc");
```

**validCombinations:** `size=large/medium/small` × `type=textOnly/rightAction/trailingIcon`

---

## Information

**defaultVariantKey:** `36909dc455726410527406e8b68693047381617c`
**componentSetKey:** `579b7b1c9122b2f1fc9298c42c7eadb2c0ab223a`

**Dùng khi:** Thông báo inline có context trong flow (warning/error inline)

**⚠️ KHÔNG có state=info trong DS — fallback state=default**

**state guide:**
| state | Dùng cho |
|---|---|
| `default` | Thông tin trung tính, hướng dẫn |
| `warning` | Cảnh báo cần chú ý, còn tiếp tục được |
| `error` | Lỗi validation inline, không thể tiếp tục |

**type:** `default` | `icon` (có icon slot) | `image` (có image slot)

**Props:**
| Key | Type | Default |
|---|---|---|
| `title#482:0` | TEXT | Tiêu đề |
| `description#482:10` | TEXT | Nội dung không quá 2 dòng |
| `CTA#482:20` | TEXT | Button |
| `showIconClose#482:90` | BOOLEAN | True |
| `hasTitle#482:100` | BOOLEAN | True |
| `hasAction#482:110` | BOOLEAN | True |
| `Icon#1414:218` | INSTANCE_SWAP | 1345:4365 |
| `image#1433:0` | INSTANCE_SWAP | 318:38760 |
| `type` | VARIANT | default |
| `state` | VARIANT | default |

```js
const title = inst.findOne(n => n.name === "title" && n.type === "TEXT");
const desc  = inst.findOne(n => n.name === "description" && n.type === "TEXT");
const cta   = inst.findOne(n => n.name === "CTA" && n.type === "TEXT");
```

**validCombinations:** `type=default/icon/image` × `state=default/warning/error`

---

## TrustBanner

**defaultVariantKey:** `4867b0ed38cb28ad07876856ca25d99a70c1b638`
**componentSetKey:** `280cbc1314635b3f595b6bd46823d8971f3bd4da`

**Dùng khi:** Trust signal "Thanh toán an toàn" cuối màn hình thanh toán

**Props:**
| Key | Type | Default |
|---|---|---|
| `language` | VARIANT | vn |

**⚠️ Layer name là toàn bộ text:**
```js
const body     = inst.findOne(n => n.type === "TEXT" && n.parent?.name === "content");
const btnLabel = inst.findOne(n => n.name === "label" && n.type === "TEXT"
                                && n.parent?.name === "Button");
```

**validCombinations:** `language=vn/en`

---

## Collapse

**defaultVariantKey:** `d86cdc45093fc38cf3abbb942b3527dc971632b0`
**componentSetKey:** `99c185a863903ee405363505df362ec803f65ad4`

**Props:**
| Key | Type | Default |
|---|---|---|
| `showBorder#2285:23` | BOOLEAN | False |
| `expandDefault` | VARIANT | false |

**⚠️ 2 "Sub-title" TEXT nodes — bắt buộc scope parent:**
```js
const title     = inst.findOne(n => n.name === "More details" && n.type === "TEXT");
const headerSub = inst.findOne(n => n.name === "Sub-title" && n.parent?.name === "Title");
const bodySub   = inst.findOne(n => n.name === "Sub-title"
                             && n.parent?.name === "Content" && n.type === "TEXT");
```

**validCombinations:** `expandDefault=false/true`

---

## Logo

**defaultVariantKey:** `bd42e0e1ec952104d07efef21d19edc06aea801f`
**componentSetKey:** `657bec3046076dfca1023dde720dd10be1bf4623`

**Dùng khi:** Logo ngân hàng/tổ chức

**Props:**
| Key | Type | Default |
|---|---|---|
| `useBorder#3271:677` | BOOLEAN | True |
| `useBackground#3271:680` | BOOLEAN | True |
| `source#3275:683` | INSTANCE_SWAP | 318:38099 |
| `type` | VARIANT | image |
| `useShadow` | VARIANT | true |

**Import bank logo:**
```js
// Tên bank logo theo convention: "vietcombank/icon", "techcombank/icon"
// Tra trong asset-registry.md để lấy key
const bankComp = await figma.importComponentByKeyAsync("{bankLogoKey}");
// Swap vào source slot
const sourceSlot = inst.findOne(n => n.name === "source" && n.type === "INSTANCE");
sourceSlot.swapComponent(bankComp);
```

**validCombinations:** `type=image/icon` × `useShadow=true/false`

---

## Rating

**defaultVariantKey:** `80200bbfbe71edad26953a416c3954d38c01a038`
**componentSetKey:** `0bcf66f9ec3f9eb3a5463f92cd34002c3f6c37b1`

**Props:**
| Key | Type | Default |
|---|---|---|
| `size` | VARIANT | small |
| `rating` | VARIANT | 0 |

**rating:** `0`, `0.5`, `1`, `1.5`, `2`, `2.5`, `3`, `3.5`, `4`, `4.5`, `5`

> Không có TEXT. `setProperties()` là đủ.

**validCombinations:** `size=small/medium/large` × `rating=0/0.5/1/1.5/2/2.5/3/3.5/4/4.5/5`
