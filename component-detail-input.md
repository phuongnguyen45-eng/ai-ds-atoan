# Component Detail — Input / Form
> Input, InputMoney, InputTextArea, InputSearch, InputDropDown, InputPhoneNumber, InputOTP, AutoComplete, CheckBox, Radio, Switch, Slider, Ranger, Stepper, DateTimePicker, Calendar, PIN

---

## State guide chung cho Input components

| State | Khi nào |
|---|---|
| `default` | Chưa touch, chờ input |
| `active` | Đang focus (cursor nhấp nháy) |
| `typing` | Đang gõ |
| `filled` | Đã nhập, blur khỏi field |
| `error` | Validation fail (client-side) |
| `disabled` | Field không cho nhập |

---

## Input

**defaultVariantKey:** `1fc6bd87b9081a4cfc4ec3d338d90a14484a8fa0`
**componentSetKey:** `f42e8315f0ce20222060019617317435e08c5dc3`

**Dùng khi:** Nhập text 1 dòng thông thường (tên, địa chỉ, email, số tài khoản)

**Props:**
| Key | Type | Default |
|---|---|---|
| `placeholder#478:50` | TEXT | Placeholder Text |
| `showClearIcon#478:675` | BOOLEAN | True |
| `showHintText#478:700` | BOOLEAN | False |
| `showTrailing#478:725` | BOOLEAN | True |
| `showLeadingIcon#478:750` | BOOLEAN | False |
| `Helper-text#1415:100` | TEXT | Helper text |
| `inputValue#1415:125` | TEXT | Placeholder Text |
| `loading#3005:50` | BOOLEAN | False |
| `state` | VARIANT | default |
| `size` | VARIANT | large |
| `fontWeight` | VARIANT | default |

**Layer walk:**
```js
const placeholder = inst.findOne(n => n.name === "placeholder" && n.type === "TEXT");
const hint        = inst.findOne(n => n.name === "Hint");
const helperText  = inst.findOne(n => n.name === "Helper-text" && n.type === "TEXT");
hint.visible = true; // bật helper text
await figma.loadFontAsync(placeholder.fontName);
placeholder.characters = "Nhập tên người nhận";
```

**validCombinations:** `state=default/active/typing/filled/error/disabled` × `size=large/small` × `fontWeight=default/bold`

---

## InputMoney

**defaultVariantKey:** `ffdbc976e30ec9e2ac5cff6a1ea50fef8fea4975`
**componentSetKey:** `ea82d799cac4b4548087d898fa0b5dc4277a51aa`

**Dùng khi:** Nhập số tiền VND, tự format

**trailing guide:**
- `icon` → slot cho currency picker icon, clear icon
- `text` → hiển thị text đơn vị (VND, USD)

**Props:**
| Key | Type | Default |
|---|---|---|
| `placeholder#470:96` | TEXT | 0đ |
| `showClearIcon#470:504` | BOOLEAN | True |
| `showHintText#470:528` | BOOLEAN | False |
| `showTrailing#470:552` | BOOLEAN | True |
| `showLeadingIcon#470:576` | BOOLEAN | False |
| `showFloatingLabel#470:624` | BOOLEAN | True |
| `Helper-text#1415:354` | TEXT | Helper text |
| `textTrailing#1415:378` | TEXT | Text Trailing |
| `loading#3005:230` | BOOLEAN | False |
| `state` | VARIANT | default |
| `size` | VARIANT | large |
| `trailing` | VARIANT | icon |

**⚠️ SPLIT setProperties:**
```js
inst.setProperties({ "state": "error", "size": "large", "trailing": "icon" });
inst.setProperties({
  "showClearIcon#470:504": true,
  "showHintText#470:528": true,
  "showTrailing#470:552": true
});
// Set error helper text
const hint   = inst.findOne(n => n.name === "Hint");
const helper = inst.findOne(n => n.name === "Helper-text" && n.type === "TEXT");
hint.visible = true;
await figma.loadFontAsync(helper.fontName);
helper.characters = "Số tiền tối thiểu 1.000đ";
```

**validCombinations:**
- `state=default/active/typing/filled/error/disabled` × `size=large/small` × `trailing=icon`
- `state=default/active/typing/filled/error/disabled` × `size=large/small` × `trailing=text`
- (xem đầy đủ trong component-registry-v2.md)

---

## InputTextArea

**defaultVariantKey:** `b85159e4ebdc4b089edc174607f60306c2c2ce03`
**componentSetKey:** `913eace972f2c1170e2dc3b8ff63cd56d968c22e`

**Dùng khi:** Nhập text nhiều dòng (nội dung CK, ghi chú, mô tả)

**Props:**
| Key | Type | Default |
|---|---|---|
| `floatingIcon#132:21` | BOOLEAN | True |
| `hintText#686:6` | TEXT | Helper text |
| `placeholder#686:7` | TEXT | Placeholder Text |
| `counter#1415:561` | TEXT | 0/300 |
| `state` | VARIANT | default |

**Layer walk:**
```js
const placeholder = inst.findOne(n => n.name === "placeholder" && n.type === "TEXT");
const counter     = inst.findOne(n => n.name === "counter" && n.type === "TEXT");
const hint        = inst.findOne(n => n.name === "Hint");
const helperText  = hint.findOne(n => n.name === "Helper-text" && n.type === "TEXT");
await figma.loadFontAsync(counter.fontName);
counter.characters = "0/200";
```

**validCombinations:** `state=default/active/typing/filled/error/disabled`

---

## InputSearch

**defaultVariantKey:** `d7b19ac9287453bcc71d1e0e82742a15a0447f0c`
**componentSetKey:** `03787d1b6096a341f1a4b2ce32bae0d933b2867d`

**Dùng khi:** Search bar màn hình search độc lập

**hasColorBG:** `true` = nền có màu (trong Header gradient) | `false` = nền trắng

**Props:**
| Key | Type | Default |
|---|---|---|
| `showButtonText#475:144` | BOOLEAN | True |
| `showIconTrailing#475:153` | BOOLEAN | False |
| `showBackButton#475:162` | BOOLEAN | True |
| `text#1415:529` | TEXT | Search |
| `btnCancel#1415:538` | TEXT | Hủy |
| `state` | VARIANT | default |
| `hasColorBG` | VARIANT | true |

**Layer walk:**
```js
const searchText = inst.findOne(n => n.name === "text" && n.type === "TEXT");
const cancelBtn  = inst.findOne(n => n.name === "btnCancel" && n.type === "TEXT");
const backBtn    = inst.findOne(n => n.name === "btnBack" && n.type === "INSTANCE");
```

**validCombinations:** `state=default/active/filled/typing` × `hasColorBG=true/false`

---

## InputDropDown

**defaultVariantKey:** `6f3a7ea349bf5a6ad1a7a6661e0426bf252ac885`
**componentSetKey:** `539e194fe6e766f11704058fa6740c4ab912f159`

**Dùng khi:** Input với dropdown chọn option (tỉnh/thành, loại tài khoản)

**Props:**
| Key | Type | Default |
|---|---|---|
| `showFloatingLabel#107:14` | BOOLEAN | True |
| `placeholder#108:17` | TEXT | Placeholder Text |
| `Helper-text#1415:176` | TEXT | Helper text |
| `showLeadingIcon#4618:0` | BOOLEAN | True |
| `showHintText#11269:0` | BOOLEAN | False |
| `state` | VARIANT | default |
| `size` | VARIANT | large |
| `showPlaceholder` | VARIANT | true |

**⚠️ floating label "label" trùng tên FRAME:**
```js
const placeholder   = inst.findOne(n => n.name === "placeholder" && n.type === "TEXT");
const floatingLabel = inst.findOne(n => n.name === "label" && n.type === "TEXT"
                                    && n.parent?.name === "content");
const hint          = inst.findOne(n => n.name === "Hint");
```

**validCombinations:** `state=default/filled/error/disabled` × `size=large/small` × `showPlaceholder=true/false`

---

## InputPhoneNumber

**defaultVariantKey:** `ac2c3ea8761cc2695e84df9dbc41963d31cf6add`
**componentSetKey:** `0f9864861f57d0e12cb6fd6c8bcbfe6f679994bd`

**Props:**
| Key | Type | Default |
|---|---|---|
| `showLeadingIcon#1445:88` | BOOLEAN | True |
| `loading#3005:265` | BOOLEAN | False |
| `showClearIcon#24091:7` | BOOLEAN | True |
| `showHintText#24091:21` | BOOLEAN | True |
| `placeholder#24091:28` | TEXT | 0123456789 |
| `state` | VARIANT | default |
| `size` | VARIANT | small |

**⚠️ Phone code layer tên là "+84":**
```js
const placeholder = inst.findOne(n => n.name === "placeholder" && n.type === "TEXT");
const phoneCode   = inst.findOne(n => n.name === "+84" && n.type === "TEXT");
const hint        = inst.findOne(n => n.name === "Hint");
```

**validCombinations:** `state=default/active/typing/filled/error` × `size=large/small`

---

## InputOTP

**defaultVariantKey:** `b41ac067a907e9dc12f8f4e70dac38fbb1105921`
**componentSetKey:** `33aa33f97ef62ff7fc16126692ea51d084213173`

**Props:**
| Key | Type | Default |
|---|---|---|
| `Label#725:0` | TEXT | Nhập mã xác thực OTP |
| `errorMessage#725:7` | TEXT | Error message |
| `placeholderText#728:0` | TEXT | Placeholder Text |
| `state` | VARIANT | empty |
| `error` | VARIANT | false |
| `length` | VARIANT | 4 |

**length:** `4`, `6`, `8`, `10`, `nonIdentify`

**⚠️ Label layer tên có emoji:**
```js
const label = inst.findOne(n => n.name === "✏️-Label" && n.type === "TEXT");
const cells = inst.findAll(n => n.name === "_ItemOTP");
const cell0 = cells[0].findOne(n => n.name === "Input value" && n.type === "TEXT");
```

**validCombinations:**
- `state=empty/focus/typing` × `error=false` × `length=4/6/8/10/nonIdentify`
- `state=filled` × `error=false/true` × `length=4/6/8/10`
- `state=empty` × `error=true` × `length=4/6/8/10/nonIdentify`

---

## AutoComplete

**defaultVariantKey:** `8efc0efa952861a32503ab2a0f9354cba02b38b3`
**componentSetKey:** `cb4d9c0963e1bc9d0382608606dac15bbfd86d83`

**Dùng khi:** Input với gợi ý real-time (tìm tên, địa chỉ)

**Props:**
| Key | Type | Default |
|---|---|---|
| `showImage#3705:26` | BOOLEAN | False |
| `maxItemShow` | VARIANT | 3 |

**⚠️ Nhiều "label"/"description" cùng tên — bắt buộc scope parent:**
```js
["item1","item2","item3"].forEach(itemName => {
  const item  = inst.findOne(n => n.name === itemName);
  const label = item.findOne(n => n.name === "label" && n.type === "TEXT");
  const desc  = item.findOne(n => n.name === "description" && n.type === "TEXT");
  const img   = item.findOne(n => n.name === "image" && n.type === "INSTANCE");
  img.visible = false;
});
```

**validCombinations:** `maxItemShow=3/4/5`

---

## CheckBox

**defaultVariantKey:** `ac78b9f64174e07d1298bfe791fa1f16e75a685c`
**componentSetKey:** `17917bab680a869b0c9642e790d1d9ecf8772b6d`

**Dùng khi:** Multi-select. Compose trong list row với label text.

**Props:**
| Key | Type | Default |
|---|---|---|
| `label#1965:18` | TEXT | Accept terms |
| `value` | VARIANT | false |
| `indeterminate` | VARIANT | false |
| `disabled` | VARIANT | false |

**indeterminate:** true = trạng thái "một số đã chọn" (parent checkbox trong select-all pattern)

```js
const label = inst.findOne(n => n.name === "label" && n.type === "TEXT");
```

**validCombinations:**
- `value=false/true, indeterminate=false, disabled=false/true`
- `value=false, indeterminate=true, disabled=false/true`

---

## Radio

**defaultVariantKey:** `dd133c7c2ee8f35e4ee4fa36491f1f723b3881d3`
**componentSetKey:** `3cb202382dfac9607c56349c67c1329c5d0b158e`

**Dùng khi:** Single-select bắt buộc chọn 1. Compose trong list row.

**Props:**
| Key | Type | Default |
|---|---|---|
| `showLabel#1965:20` | BOOLEAN | True |
| `label#1965:21` | TEXT | Label |
| `disabled` | VARIANT | false |
| `state` | VARIANT | unchecked |

```js
const label = inst.findOne(n => n.name === "label" && n.type === "TEXT");
```

**validCombinations:** `disabled=false/true` × `state=unchecked/checked`

---

## Switch

**defaultVariantKey:** `0a2d14efc585e63d6fdde8212cd59c9a38868563`
**componentSetKey:** `35450b090af3bee63448e44c6d3ab824782dec71`

**Dùng khi:** Toggle setting on/off. Không có label slot — compose với Text bên ngoài.

**Props:**
| Key | Type | Default |
|---|---|---|
| `disabled` | VARIANT | false |
| `value` | VARIANT | false |

> Không có TEXT hay INSTANCE_SWAP. `setProperties()` là đủ.

**validCombinations:** `disabled=false/true` × `value=false/true`

---

## Slider

**defaultVariantKey:** `6a1507a68a1ae6ca6e2d9a38d3715774af4562b0`
**componentSetKey:** `4fa9b88717301b9bc3b7014e87934fd306fd5efe`

**Dùng khi:** Single thumb range input (1 giá trị trong khoảng min-max)

**Props:**
| Key | Type | Default |
|---|---|---|
| `low#600:0` | TEXT | 25 |
| `floatingLabel#600:4` | BOOLEAN | True |
| `state` | VARIANT | default |

```js
const slider    = inst.findOne(n => n.name === "slider");
const indicator = slider.findOne(n => n.name === "indicator");
const labelNode = indicator.findOne(n => n.name === "label" && n.type === "TEXT");
```

**validCombinations:** `state=default/active/disabled`

---

## Ranger

**defaultVariantKey:** `34131b72edb59a2895ef2fca5f4d56fe13d46454`
**componentSetKey:** `0950cb0aaf76487ac76d34ddf1a0cd4f102a68af`

**Dùng khi:** Dual thumb — chọn range (từ giá → đến giá)

**Props:**
| Key | Type | Default |
|---|---|---|
| `floatingLabel#399:24` | BOOLEAN | False |
| `low#4954:0` | TEXT | 25 |
| `state` | VARIANT | active |

```js
const slider = inst.findOne(n => n.name === "slider");
const ind1   = slider.findOne(n => n.name === "indicator1");
const ind2   = slider.findOne(n => n.name === "indicator2");
const label1 = ind1.findOne(n => n.name === "label" && n.type === "TEXT");
const label2 = ind2.findOne(n => n.name === "label" && n.type === "TEXT");
```

**validCombinations:** `state=active/disabled`

---

## Stepper

**defaultVariantKey:** `47d68d04a1c3726fe8bad17a507d9cb6da936657`
**componentSetKey:** `3429cb28bf832cd0c50a62ec5e424a98b0ff28a0`

**Props:**
| Key | Type | Default |
|---|---|---|
| `value#769:0` | TEXT | 1 |
| `size` | VARIANT | large |

**⚠️ Value layer name là số "1" — scope parent:**
```js
const valueNode = inst.findOne(n => n.parent?.name === "value" && n.type === "TEXT");
await figma.loadFontAsync(valueNode.fontName);
valueNode.characters = "3";
```

**validCombinations:** `size=large/small`

---

## DateTimePicker

**defaultVariantKey:** `4e64adbf3575bba7e6df65dfb33ce870d6d52a4b`
**componentSetKey:** `be02f04bb5f8505b2d1827e75abd209859a28d40`

**format:** `DD-MM-YYYY`, `HH:mm`, `DD-MM-YYYY HH:mm`

**Props:**
| Key | Type | Default |
|---|---|---|
| `column1/2/3#1414:201/205/209` | INSTANCE_SWAP | 318:15251 |
| `format` | VARIANT | DD-MM-YYYY |

> ⚠️ Không nên set text thủ công từng row — để Figma render theo variant.

**validCombinations:** `format=DD-MM-YYYY/HH:mm/DD-MM-YYYY HH:mm`

---

## Calendar

**defaultVariantKey:** `86d38d07a34b7c8730421c96164b6d1efd8753b1`
**componentSetKey:** `40a0f5609f76944c22a57b860413d01818c2cad9`

**Props:**
| Key | Type | Default |
|---|---|---|
| `hideHeaderTab#449:0` | BOOLEAN | False |
| `showLabel#3346:761` | BOOLEAN | True |
| `priceList` | VARIANT | false |
| `isShowLunar` | VARIANT | false |
| `mode` | VARIANT | unselected |

**mode:** `unselected` | `singleDate` | `doubleDate` (date range)
**priceList:** `true` = hiển thị giá dưới mỗi ngày (booking)
**isShowLunar:** `true` = hiển thị ngày âm lịch

**validCombinations:** `priceList=false/true` × `isShowLunar=false/true` × `mode=unselected/singleDate/doubleDate`

---

## PIN

**defaultVariantKey:** `fa741aad58998a10fb34c8413e29d5ea403e4ce1`
**componentSetKey:** `b6e59a373727b85b5ca1c4762601669b83ec0a48`

**Props:**
| Key | Type | Default |
|---|---|---|
| `state` | VARIANT | default |
| `length` | VARIANT | 6 |

**state:** `default/typing/error/filled`
**length:** `6` | `8`

> Không có TEXT layer. Chỉ VECTOR dots. `setProperties()` là đủ.

**validCombinations:** `state=default/error/typing/filled` × `length=6/8`
