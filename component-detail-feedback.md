# Component Detail — Feedback
> Toast, Popup, Tooltip, Spinner, Loader, ProgressBar, ProgressInfoHorizontal, ProgressInfoVertical, SuggestAction

---

## Toast

**defaultVariantKey:** `c1cb65c2b7df403c6256e963509bf76a65bf3ca7`
**componentSetKey:** `7b963f6c9d4e8362aafc0a69c6e0856298fab32c`

**Dùng khi:** Feedback thoáng qua (2-3 giây, tự dismiss)
**KHÔNG dùng khi:** Lỗi cần đọc kỹ → Information | Lỗi cần action → Popup

**type guide:**
| type | Dùng cho |
|---|---|
| `success` | Action thành công (chuyển tiền OK, lưu thành công) |
| `warning` | Cảnh báo nhẹ, không block flow |
| `default` | Info trung tính |

**Props:**
| Key | Type | Default |
|---|---|---|
| `undoTitle#1165:4` | TEXT | Back |
| `showUndoButton#1165:5` | BOOLEAN | True |
| `showIcon#1165:6` | BOOLEAN | True |
| `title#1165:7` | TEXT | Saved successfully |
| `type` | VARIANT | default |

**Layer walk:**
```js
const msg    = inst.findOne(n => n.name === "text" && n.type === "TEXT");
const undoTx = inst.findOne(n => n.name === "Back" && n.type === "TEXT");
const action = inst.findOne(n => n.name === "Action");
action.visible = false; // ẩn undo button
await figma.loadFontAsync(msg.fontName);
msg.characters = "Chuyển tiền thành công";
```

**⚠️ Floating — KHÔNG append vào body flow:**
```js
toast.layoutPositioning = "ABSOLUTE";
screenFrame.appendChild(toast); // append cuối
toast.x = (screenFrame.width - toast.width) / 2;
toast.y = screenFrame.height - toast.height - 100; // cách bottom
```

**validCombinations:** `type=default/success/warning`

---

## Popup

**defaultVariantKey:** `fa5895e77dcbd08f745bceeb2b215a68586ce44e`
**componentSetKey:** `15e9642b1d7be7bde5113870bb2ce5006e66e52b`

**Dùng khi:** Lỗi/confirm cần user dismiss, hoặc action không thể undo

**type guide:**
| type | Dùng cho |
|---|---|
| `notify` | Thông báo thông thường, có thể có image |
| `error` | Lỗi từ API (hết tiền, giao dịch thất bại) |

**buttonDirection:** `row` = buttons ngang | `column` = buttons dọc | `auto` = tự chọn

**Props:**
| Key | Type | Default |
|---|---|---|
| `showCloseIcon#379:20` | BOOLEAN | True |
| `showImage#989:0` | BOOLEAN | True |
| `showInput#1299:0` | BOOLEAN | False |
| `errorCode#1416:29` | TEXT | Mã: 123456 |
| `showSecondary#2327:0` | BOOLEAN | True |
| `title#2964:4` | TEXT | Tiêu đề |
| `description#2964:9` | TEXT | Nội dung mô tả |
| `type` | VARIANT | notify |
| `buttonDirection` | VARIANT | row |

**Layer walk:**
```js
const title   = inst.findOne(n => n.name === "title" && n.type === "TEXT");
const desc    = inst.findOne(n => n.name === "description" && n.type === "TEXT");
const btnP    = inst.findOne(n => n.name === "btnPrimary");
const btnS    = inst.findOne(n => n.name === "btnSecondary");
const pLabel  = btnP.findOne(n => n.name === "label" && n.type === "TEXT");
const sLabel  = btnS.findOne(n => n.name === "label" && n.type === "TEXT");
await figma.loadFontAsync(title.fontName);
title.characters = "Số dư không đủ";
desc.characters  = "Vui lòng nạp thêm tiền vào ví MoMo";
pLabel.characters = "Nạp tiền ngay";
sLabel.characters = "Để sau";
```

**validCombinations:** `type=notify/error` × `buttonDirection=row/column/auto`

---

## Tooltip

**defaultVariantKey:** `320a27fa2045950ad573db75a10ca7645dadd219`
**componentSetKey:** `45f31f92407d76a5d9ba4f79f4d31ed3f0a43257`

**Dùng khi:** Giải thích thêm khi user tap icon "?"

**Props:**
| Key | Type | Default |
|---|---|---|
| `showButtons#551:26` | BOOLEAN | False |
| `showCloseIcon#551:39` | BOOLEAN | True |
| `placement` | VARIANT | bottom |
| `align` | VARIANT | start |

**placement:** `top`, `bottom`, `left`, `right`
**align:** `start`, `center`, `end`

> Content text nằm trong nested INSTANCE — inspect thêm nếu cần set text bên trong.

**validCombinations:** `placement=top/bottom/left/right` × `align=start/center/end`

---

## Spinner

**defaultVariantKey:** `eb3e3e3ae0d089648b40d01cff0f6244f1a268b4`
**componentSetKey:** `260422fb8d2b60414c920bf665f464137711a56f`

**Dùng khi:** Loading inline nhỏ (trong Button khi loading, trong card)

**Props:**
| Key | Type | Default |
|---|---|---|
| `type` | VARIANT | default |

**type:** `default` = gray | `color` = pink brand

> Không có TEXT. `setProperties()` là đủ.

**validCombinations:** `type=default/color`

---

## Loader

**defaultVariantKey:** `7546d1f246a672de464e63ad0da696c1a516b6d6`
**componentSetKey:** `fef0dca08259cbb0ff49b4dd49edc5a0507fc63d`

**Dùng khi:** Loading toàn màn hoặc section lớn

**Props:**
| Key | Type | Default |
|---|---|---|
| `type` | VARIANT | default |

> Không có TEXT. Center trong screen frame.

**validCombinations:** `type=default/color`

---

## ProgressBar

**defaultVariantKey:** `49585d941e3c622597119721d23f1ff95ce80884`
**componentSetKey:** `49585d941e3c622597119721d23f1ff95ce80884`

**Dùng khi:** Progress liên tục (upload, download, KYC step)

> ⚠️ Standalone component — componentSetKey = defaultVariantKey. Không có variants.

```js
const comp = await figma.importComponentByKeyAsync("49585d941e3c622597119721d23f1ff95ce80884");
const inst = comp.createInstance();
```

---

## ProgressInfoHorizontal

**defaultVariantKey:** `cfd39510d88e98ad86b0420a3d7d507e6242c365`
**componentSetKey:** `b9d036c49fc1f01f76866bac76c8b3124326c085`

**Dùng khi:** Progress steps ngang có label (timeline giao dịch)

**Props:**
| Key | Type | Default |
|---|---|---|
| `size` | VARIANT | small |
| `steps` | VARIANT | 3 |
| `align` | VARIANT | left |

**Layer walk:**
```js
const items = inst.findAll(n => n.name === "_itemHorizontal");
items.forEach(item => {
  const content = item.findOne(n => n.name === "_contentTimelineHorizontal");
  const title   = content.findOne(n => n.name === "title" && n.type === "TEXT");
  const desc    = content.findOne(n => n.name === "description" && n.type === "TEXT");
});
```

**validCombinations:** `size=small/large` × `steps=3/4` × `align=left/right/center/stretch`

---

## ProgressInfoVertical

**defaultVariantKey:** `8e4a78ed09eaa209b6d17c829342efcf33541359`
**componentSetKey:** `e28e1f4ca28db056f5fee6d6020b63d8e0c55e58`

**Dùng khi:** Progress steps dọc có label (timeline delivery)

**Props:**
| Key | Type | Default |
|---|---|---|
| `size` | VARIANT | small |
| `steps` | VARIANT | 3 |

**⚠️ DS typo: layer name "stepTiltle" (2 chữ l):**
```js
const items = inst.findAll(n => n.name === "_itemVertical");
items.forEach(item => {
  const content = item.findOne(n => n.name === "_itemContentVertical");
  const title   = content.findOne(n => n.name === "stepTiltle" && n.type === "TEXT"); // typo intentional
  const desc    = content.findOne(n => n.name === "description" && n.type === "TEXT");
});
```

**validCombinations:** `size=small/large` × `steps=3/4`

---

## SuggestAction

**defaultVariantKey:** `95f0a225e24e18d2efe13c4511a1dd87603843e1`
**componentSetKey:** `95f0a225e24e18d2efe13c4511a1dd87603843e1`

**Dùng khi:** Empty state CTA, gợi ý action tiếp theo, onboarding hint

> ⚠️ Standalone — componentSetKey = defaultVariantKey. Import trực tiếp.

**Props:**
| Key | Type | Default |
|---|---|---|
| `message#532:0` | TEXT | Hành động đề xuất... |
| `showIcon#532:1` | BOOLEAN | True |
| `buttonTitle#532:3` | TEXT | Button |
| `boldMessage#532:4` | TEXT | (empty) |
| `onClose#538:0` | BOOLEAN | True |
| `onPressButton#538:1` | BOOLEAN | True |
| `Icon#1417:108` | INSTANCE_SWAP | 1345:4373 |
| `Button#1417:109` | INSTANCE_SWAP | 427:19491 |

```js
const comp = await figma.importComponentByKeyAsync("95f0a225e24e18d2efe13c4511a1dd87603843e1");
const inst = comp.createInstance();
const msg  = inst.findOne(n => n.name === "message" && n.type === "TEXT");
const btn  = inst.findOne(n => n.name === "buttonTitle" && n.type === "TEXT");
```
