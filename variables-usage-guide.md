# Variables Usage Guide — MoMo Design System

> Hướng dẫn KHI NÀO dùng token nào + key để gọi trực tiếp.
> Không cần tra thêm variable-registry.md — file này đã có đủ.

---

## Cách dùng key

```js
// Color variable
const v = await figma.variables.importVariableByKeyAsync("{key}");
const paint = { type: "SOLID", color: { r:0, g:0, b:0 } };
node.fills   = [figma.variables.setBoundVariableForPaint(paint, "color", v)];
node.strokes = [figma.variables.setBoundVariableForPaint(paint, "color", v)];

// Float variable (spacing / radius)
node.setBoundVariable("paddingLeft", v);
node.setBoundVariable("paddingTop", v);
node.setBoundVariable("paddingRight", v);
node.setBoundVariable("paddingBottom", v);
node.setBoundVariable("itemSpacing", v);
node.setBoundVariable("cornerRadius", v);

// Text style
const style = await figma.importStyleByKeyAsync("{key}");
textNode.textStyleId = style.id;

// Gradient stop → KHÔNG bind variable được → dùng hex trực tiếp
gradientStop.color = { r: 0.922, g: 0.184, b: 0.588, a: 1 };
```

**Nguyên tắc:**
```
1. Semantic token (colors/, Spacing/, Radius/) → luôn ưu tiên
2. Primitive token (Colors/) → chỉ khi semantic không cover
3. Hex literal → chỉ cho gradient stops
```

---

# PHẦN 1 — SEMANTIC COLOR TOKENS

---

## 1.1 Brand

| Token | Key | Hex | Dùng cho |
|---|---|---|---|
| `colors/primary` | `7cda033edad5c82a4c6bc40656b4ed0ff43e7959` | `#eb2f96` | CTA chính, element active, icon active, progress fill, toggle ON |
| `colors/secondary` | `b3c13d558bca0a74d5508a5235ebe717a887a65f` | `#f7acd5` | Hover/pressed của primary, avatar bg, decorative |
| `colors/gradient` | `164facac55a34b6e6b91eba8eea5938734a2f121` | `#fdcade` | Gradient stop cuối header. ⚠️ Chỉ dùng hex cho gradient |

---

## 1.2 Background

| Token | Key | Hex | Dùng cho |
|---|---|---|---|
| `colors/background/default` | `ead2cde6471fc79619a7cf93517ab23f483c04ce` | `#f2f2f6` | Background toàn màn hình (screen body) |
| `colors/background/surface` | `c1c4f59f3798892232dc38e89d98bd669526c8c7` | `#ffffff` | Card, sheet, modal, input bg — mọi thứ "nổi" trên default |
| `colors/background/tonal` | `33e78a6f2ffb8148d4965f349cbc4b169c7bc667` | `#fdeaf4` | Avatar placeholder, selected row, icon container brand nhẹ |
| `colors/background/pressed` | `ed20ec12618d54a9acd699fd6ab4622cb02c01e6` | `#dfdfe6` | Khi tay đang chạm (tạm thời) |
| `colors/background/selected` | `e67fafe56e5cc7972ead18bb4d31f5ece198bc57` | `#fef4fa` | Đã chọn xong (persistent) |
| `colors/background/disable` | `d0a2380630a9708a1bc300b8f15aaaf50ca8bf07` | `#ebebf2` | Background element disabled |

---

## 1.3 Text

| Token | Key | Hex | Dùng cho |
|---|---|---|---|
| `colors/text/default` | `c911d0a3ce09c0ba43ba1d5e9d2d24505eef546c` | `#303233` | Text chính — mặc định khi không có lý do khác |
| `colors/text/secondary` | `569f5f525976c272d513c43957a901653fcab606` | `#484848` | Text phụ quan trọng (sub-label, metadata) |
| `colors/text/hint` | `603755126f004ff23b4eba4bf141f122bf8a2f3b` | `#727272` | Placeholder, helper text, timestamp, caption |
| `colors/text/disable` | `85a409268c71c01d9f5ae5ab2b04e29a52dd518f` | `#c6c6c6` | Text trên element disabled |

---

## 1.4 Border

| Token | Key | Hex | Dùng cho |
|---|---|---|---|
| `colors/border/default` | `5404d13a6dfad6a3ef629153609dd9b9636210b2` | `#e8e8e8` | Divider, border card, border input, separator list |
| `colors/border/disable` | `37a2922d803ca9ac6bbec760e7a0abd80d08b5ec` | `#f9f9f9` | Border element disabled |

---

## 1.5 Success / Warning / Error / Highlight / Interactive

| Token | Key | Hex | Dùng cho |
|---|---|---|---|
| `colors/success/primary` | `6b6c9270a71d62c94c88310a174ac8592598a01d` | `#34c759` | Icon check, text "Thành công" |
| `colors/success/secondary` | `0581f759cef0825f3cfb49ad67f97e0a089f2a5f` | `#aee9bd` | Border success |
| `colors/success/container` | `075bc5f4e6b6d62952899dd06754364fa16ac931` | `#d6f4de` | Background success banner/toast |
| `colors/warning/primary` | `1f55cce995cbb1a531925c20e553f53cd3dc1802` | `#fa541c` | Cảnh báo còn action được (chưa fail) |
| `colors/warning/secondary` | `0f33ddfb96f0519cadfd243da9cdb979ab687080` | `#fdbba4` | Border warning |
| `colors/warning/container` | `91308894adb447edf73614dc832aff5e00bbb974` | `#feddd2` | Background warning banner |
| `colors/error/primary` | `a416fe6291a046c32a92cdc0640091f9cdda3ba4` | `#f5222d` | Icon lỗi, text lỗi, helper text invalid |
| `colors/error/secondary` | `ff4f6d2ba4404c2b94ddf230a42476cc0de90859` | `#fba7ab` | Border error |
| `colors/error/container` | `fa5d3a4b01cde9863ab85340c31451cd5372b0ae` | `#fdd3d5` | Background error message/toast |
| `colors/highlight/primary` | `e8f9575b211a8c8dfa51944a40fe3c6afb17a7c5` | `#13c2c2` | Badge "Mới", promo accent |
| `colors/highlight/secondary` | `04394cec83198f4e6b2a5c8ba3fe13e95b4b214b` | `#a1e7e7` | Border highlight |
| `colors/highlight/container` | `c2a0259af0307b8fb6eb9da93f3e0aae3024178d` | `#d0f3f3` | Background highlight tag |
| `colors/interactive/primary` | `dde3ce5bcfc9eb1ddb7c787f36b219d228229121` | `#007aff` | Link text, "Ngân hàng" tab text |
| `colors/interactive/secondary` | `9c3893bf49884f44185f89597114f8c8aed9e03b` | `#99caff` | Border interactive |
| `colors/interactive/container` | `5dd72fdf7349f32c92ced8e636ec60a2def2457d` | `#cce4ff` | Background "Ngân hàng" tab, blue card |

**Warning vs Error:**
```
warning → còn tiếp tục được (sắp hết hạn, cần xác minh)
error   → đã fail (sai OTP, hết tiền, số tiền không hợp lệ)
```

---

# PHẦN 2 — PRIMITIVE COLOR TOKENS

> Chỉ dùng khi semantic không cover. Hay dùng nhất:

| Token | Key | Hex | Semantic tương đương |
|---|---|---|---|
| `Colors/black_01` | `48bb0f3fad578a37ba43574610975f47626daf1e` | `#ffffff` | Text trắng trên button primary |
| `Colors/black_04` | `d1b5f98a08163804a0979a0bbab40c672704d04c` | `#e8e8e8` | = colors/border/default |
| `Colors/black_08` | `18906d9b0e7d20b2bf12821b05ec024f24f28e47` | `#c6c6c6` | = colors/text/disable |
| `Colors/black_12` | `92b22c21fb949a3501c47dca477fd8fb54e8d33a` | `#727272` | = colors/text/hint |
| `Colors/black_17` | `f7af165c535d33145ccdbac46fd8923e6ac28659` | `#303233` | = colors/text/default |
| `Colors/pink_03` | `13ef3b5ac71518899ec491befb672649b645cd07` | `#eb2f96` | = colors/primary. Dùng cho Tag customColor |
| `Colors/pink_09` | `379d18a40b78b739b373ca6d7185574a194f72f2` | `#fdeaf4` | = colors/background/tonal |

**Full Black scale:**

| Token | Key | Hex |
|---|---|---|
| `Colors/black_02` | `b2ac482469cf625b2b8dc4ef749ac66f8e6228a3` | `#f9f9f9` |
| `Colors/black_03` | `ce9ce9256fa66a375f2f21450bee69ca55098231` | `#f0f0f0` |
| `Colors/black_05` | `b09f6d4847b715c2dd12bf54ca5e2b7603d63f18` | `#e5e5e5` |
| `Colors/black_06` | `1176e49be467a0872972adffe594832f24ae71ce` | `#d8d8d8` |
| `Colors/black_07` | `ac693a088ad4e87b6193ae13e5b1222e74f718d8` | `#cccccc` |
| `Colors/black_09` | `4f75a90c79a744e200816910d0fd131779b15b40` | `#b9b9b9` |
| `Colors/black_10` | `e7ff5fd2785845c7c6294e35184a0ddef7826e1a` | `#a0a0a0` |
| `Colors/black_11` | `11027b3615c7a3f1884bba701ad698ab15d29cd9` | `#878787` |
| `Colors/black_13` | `75d43629ff56778c814609366822a01fe7d505d1` | `#646464` |
| `Colors/black_14` | `93b52ae06fbfcc5a67b8c82b39e89ddcd93c1eec` | `#565656` |
| `Colors/black_15` | `9e935eae4e04ad1214d8d05f14838d1547a4d291` | `#484848` |
| `Colors/black_16` | `5063ca159fd21d4a9a13485ea9a7ea4f888e5bc9` | `#404040` |
| `Colors/black_18` | `20194633ef77fab80a66d0bc0eb65928023907c6` | `#242424` |
| `Colors/black_19` | `ddb2e026d64a62dbeab7bb7b680560243e9dcb93` | `#18191a` |
| `Colors/black_20` | `e7b65eef82bff91a692d966219b99acc5519cad4` | `#000000` |

**Full Pink scale:**

| Token | Key | Hex |
|---|---|---|
| `Colors/pink_01` | `3c3b0a98d68a1ac029c3095ee0ca6dd2f5f52256` | `#bc2678` |
| `Colors/pink_02` | `9064b3d94e5942431b459f2061c05f5d77998947` | `#d42a87` |
| `Colors/pink_04` | `f906d0a05e3412f59dc6c2fee8ae5b2214cc47c9` | `#ed43a0` |
| `Colors/pink_05` | `fcfc4445bc2adfba876ce440f3a6231c2a5cb325` | `#ef59ab` |
| `Colors/pink_06` | `ae0c2ae3b79720c1909cefcedd556ec5af6c0eea` | `#f382c0` |
| `Colors/pink_07` | `bac422278aab9992d063282aa2ea6b3c5bb62899` | `#f7acd5` |
| `Colors/pink_08` | `893f0788bd09a4faf73ca70fb0f324cf04c305a2` | `#fbd5ea` |
| `Colors/pink_10` | `44be63eb4ac9aa11e185532c6ced3c7cab9a3266` | `#fef4fa` |
| `Colors/pink_11` | `51cdf743cd46418181d0254c95cf558a5d805140` | `#fef8fc` |
| `Colors/pink_MoMo_Branding` | `c3b4168bab96f11877db2e2ca6bbfbc2d51ef29e` | `#a50064` |

**Other scales:**

| Token | Key | Hex |
|---|---|---|
| `Colors/orange_01` | `60a397363e0a00fd43ef3ca1f83e17b92ba8f254` | `#c84316` |
| `Colors/orange_05` | `b1aaacadebcd23ce37b95fecc9ea19dcf2aca038` | `#fb7649` |
| `Colors/orange_08` | `fc2418c5a84ef24549344adcc96aa77c587e603c` | `#feddd2` |
| `Colors/orange_09` | `291ffd802d8f7d0d6bf429a3f50a912b4864db82` | `#feede8` |
| `Colors/orange_10` | `3c0b2913ce022f8b31dee2c45749e036c40923cc` | `#fff6f3` |
| `Colors/orange_11` | `f59021cc6521e98528de5b061e6024ad540418bc` | `#fefaf8` |
| `Colors/red_05` | `59a249a589af136ebbd3c847d55ce330a61f2440` | `#f74e57` |
| `Colors/red_08` | `f67f1f005fd4f65beeaa114266feb7b815a5dc1d` | `#fdd3d5` |
| `Colors/red_09` | `b4236345d4bd7a624c454950c1e6b620fe67aba4` | `#fee8ea` |
| `Colors/green_05` | `b53bb23625ac02c1871be964903a1c4064145dda` | `#5dd27a` |
| `Colors/green_08` | `e764a82627527c077957d66df82e084790029995` | `#d6f4de` |
| `Colors/green_09` | `777eb70a3b510411ff444139a39eb95dece733b6` | `#eaf9ee` |
| `Colors/blue_05` | `d9db97d97e7b168c19619971b11503c17c913c80` | `#3395ff` |
| `Colors/blue_08` | `2f16a0fe098f44e70c05801e7b1251553b0d0a26` | `#cce4ff` |
| `Colors/blue_09` | `02b8404abcacc03c5a0f50e5d10bdd4f01aefd3e` | `#e5f1ff` |
| `Colors/violet_05` | `d9433e1f98240bd4b5d1052081a22538b077d92b` | `#ab55f3` |
| `Colors/violet_09` | `f706a79ca05dc969e107d7ced39f08a6cf42953a` | `#f4e9fd` |
| `Colors/gold_05` | `12354d1fe8f892785971e841112eb94b865e23b6` | `#fba345` |
| `Colors/gold_09` | `948ac30afe477d92236f539307505a947eca84d8` | `#fef3e7` |

**Opacity:**

| Token | Key | Hex |
|---|---|---|
| `Opacity/white_20` | `dcb89904107c6820de7692202a93f4a847b028f1` | `#ffffff33` |
| `Opacity/white_40` | `dd86e6930afa344d07a11389e4c7a71fad105cd6` | `#ffffff66` |
| `Opacity/white_60` | `5ec67d3cc649673a3a3e25b469958406fbccf8db` | `#ffffff99` |
| `Opacity/white_80` | `6238432cefc4ba73c5ee6e6acca20697544a7a49` | `#ffffffcc` |
| `Opacity/black_20` | `5f3d17344a7c258e385bce9e5d88c779f476fe74` | `#00000033` |
| `Opacity/black_40` | `2a74acc01a1b4aae381172fa278a697a1194cdb7` | `#00000066` |
| `Opacity/black_60` | `2e9cea89ee045f5e4c8a8ee7299f73c8b1373987` | `#00000099` |
| `Opacity/black_80` | `3fabc78d7a4893928fd9c711d2105002dea3a783` | `#000000cc` |

---

# PHẦN 3 — SPACING TOKENS

| Token | Key | Value | Dùng cho |
|---|---|---|---|
| `Spacing/XXS` | `baceb5df02ce63f5f14070b5510e088cfd658da1` | 2px | Icon với text inline, badge offset |
| `Spacing/XS` | `72f7ed7a08846dda47be803b6967fd430cea50d6` | 4px | Gap icon-label, chip internal padding |
| `Spacing/S` | `c90d5ff2cf3d324d563f1ac049572607ed9b2eff` | 8px | Gap elements trong row, icon button padding |
| `Spacing/M` | `aeef1f8d231ce6f71edf9fa137468571924d8493` | 12px | **Padding card**, margin màn hình, gap sections nhỏ |
| `Spacing/L` | `e257ae18ccf591de8d04048f2fe7d83393aa1daa` | 16px | **Padding screen horizontal**, gap sections, list item padding |
| `Spacing/XL` | `ab29f7ff6daa436c1afab8632111715d5edbcd8e` | 24px | Gap sections lớn, padding bottom sheet |
| `Spacing/XXL` | `5a668a0f5c6d971298af35532d77d0768015ab72` | 32px | Khoảng cách lớn giữa groups |
| `Spacing/Size3XL` | `c17d096ef60bf2f8f439baf476bb2ec4d0344ef0` | 48px | Height button medium, height input |
| `Spacing/Size4XL` | `163b779f49aa43fb4558f569e3ac7c5be59d83e5` | 56px | **Height button large**, touch target |
| `Spacing/Size5XL` | `a6260af7c5284b5cfc40ec17cba49a204ae373e0` | 64px | Height header |

**Quick reference:**
```
Card padding:     Spacing/M (12px)  — key: aeef1f8d...
Screen margin:    Spacing/M (12px)  — key: aeef1f8d...
List padding H:   Spacing/L (16px)  — key: e257ae18...
Gap elements:     Spacing/S (8px)   — key: c90d5ff2...
Button height L:  Spacing/Size4XL (56px) — key: 163b779f...
Header height:    Spacing/Size5XL (64px) — key: a6260af7...
```

---

# PHẦN 4 — RADIUS TOKENS

| Token | Key | Value | Dùng cho |
|---|---|---|---|
| `Radius/XXS` | `9cdca65b560fd2c130929846616500307c4dab68` | 2px | Badge dot, indicator nhỏ |
| `Radius/XS` | `fd1075e6175ee40a9d4a0a7e37b7ab09a11c75eb` | 4px | Tag/chip nhỏ, tooltip |
| `Radius/S` | `3ce72fe309bac0f3cc64c7e7cd3bc09636a77f11` | 8px | Input field, small card |
| `Radius/M` | `be9b9c7dc43a8a10115e52da694ccfc302c19268` | 12px | **Card standard**, modal nhỏ |
| `Radius/L` | `60b6e6e46808376cfb9b49c8c2231d94996d9071` | 16px | **Bottom sheet** top corners, large card |
| `Radius/XL` | `57cf8570e3d32dcb6bbc471cfe9af24c87f5e862` | 24px | **Button MoMo pill**, search bar, full-rounded |

**Quick reference:**
```
Card:          Radius/M  (12px) — key: be9b9c7d...
Bottom sheet:  Radius/L  (16px) — key: 60b6e6e4... (top corners only)
Button:        Radius/XL (24px) — key: 57cf8570...
Input:         Radius/S  (8px)  — key: 3ce72fe3...
Search bar:    Radius/XL (24px) — key: 57cf8570...
```

---

# PHẦN 5 — TEXT STYLE KEYS

```js
const style = await figma.importStyleByKeyAsync("{key}");
textNode.textStyleId = style.id;
```

## Headline

| Style | Key | Dùng cho |
|---|---|---|
| `headline_l_bold` | `9b77eb869cb1d2f1e9d47318cddf2e1300d0e975` | Hero text, onboarding title |
| `headline_default_bold` | `fffc668dbbdc087fca5e88ed4c1e2bb87d5874af` | Page title promo screen |
| `headline_s_bold` | `2bcf587d516c828b1d5fec8d3ce0dd17dac8f0a6` | Section headline lớn |

## Header

| Style | Key | Dùng cho |
|---|---|---|
| `header_m_bold` | `b4be305a049cd8571ae4b4b908d937cc53de208f` | Screen title trong navigation bar |
| `header_default_bold` | `4519c55a3ac9cc970e5190d8e3ce2ebd202cb1be` | Card title chính, section title |
| `header_s_semibold` | `7a43638a838612e8596441e3d39e549e0cd01529` | Sub-section title, card subtitle |
| `header_xs_semibold` | `3dc2828b1aa780f656ab40fce1ee213dc8afb538` | Label nhỏ cần nổi, tag text |

## Body

| Style | Key | Dùng cho |
|---|---|---|
| `body_default_regular` | `93fdeaf970396090ca22d08c019f8cb1f72d741c` | Nội dung chính, text đọc trong card |
| `body_default_regularstrikethrought` | `f769639ca7379e1d8c4a1de44ed50e61aac2cd20` | Giá gốc bị gạch bỏ |

## Description

| Style | Key | Dùng cho |
|---|---|---|
| `description_default_regular` | `5020208e83ba84d67333d065d312881d2844b3a1` | Helper text, sub-label, mô tả phụ |
| `description_default_regularstrikethrought` | `1ab5f0098a983b3c4127af7b6b9ff4704b0dd251` | Sub-text bị gạch |
| `description_xs_regular` | `31251f6645fbdd911cd3bfe8f29e4950d3acb099` | Caption, timestamp, avatar name |
| `description_xs_regularstrikethrought` | `468c112490032a0c86f658f6fec55630589d98ac` | Caption bị gạch |

## Label

| Style | Key | Dùng cho |
|---|---|---|
| `label_default_medium` | `e164315a3b881865d4cbcd5ae1ef46f5c36a7716` | Tab label active, selected item |
| `label_s_medium` | `6eb4a86cdbf54bb1631fc78be6098ae05d2e3704` | Chip label, badge text, tab inactive |
| `label_xs_medium` | `24b5700ed9010c725f90ec5909446038d64501f2` | Bottom tab label, badge count |

## Action

| Style | Key | Dùng cho |
|---|---|---|
| `action_default_bold` | `e876429b6183c7ffd14c6c7918cbeb2352c2e086` | Button label large/medium |
| `action_s_bold` | `4988247faf88998571ed511ff996c5fb24415842` | Button label small, text link |
| `action_xs_bold` | `16fdda08d0fc2b3c5995650ea3759b7b43dc28f5` | Button label mini |
| `action_xxs_bold` | `86f8655e8fa237d49ed4d710f17b9408baf0e9cc` | Badge action |

## Quick decision

```
Navigation bar title    → header_m_bold      (b4be305a...)
Card title              → header_default_bold (4519c55a...)
Section title           → header_s_semibold   (7a436...)
Tag / chip label        → header_xs_semibold  (3dc28...)
Body text               → body_default_regular (93fdea...)
Helper / description    → description_default_regular (502020...)
Timestamp / caption     → description_xs_regular (31251f...)
Button large label      → action_default_bold (e876...)
Text link               → action_s_bold (4988...)
Bottom tab label        → label_xs_medium (24b5...)
Chip label              → label_s_medium (6eb4...)
```

## Combo text style + color

| Context | Text style key | Color key |
|---|---|---|
| Screen title | `b4be305a...` | `c911d0a3...` (text/default) |
| Card title | `4519c55a...` | `c911d0a3...` (text/default) |
| Input placeholder | `93fdeaf9...` | `603755126f...` (text/hint) |
| Helper text | `5020208e...` | `603755126f...` (text/hint) |
| Error message | `5020208e...` | `a416fe62...` (error/primary) |
| Timestamp | `31251f66...` | `603755126f...` (text/hint) |
| Button primary label | `e876429b...` | `48bb0f3f...` (black_01/white) |
| Button text/outline | `e876429b...` | `7cda033e...` (primary) |
| Tab active | `24b5700e...` | `7cda033e...` (primary) |
| Tab inactive | `24b5700e...` | `603755126f...` (text/hint) |

---

# PHẦN 6 — SAI PHỔ BIẾN

```
❌ Hardcode hex                      → ✅ importVariableByKeyAsync
❌ Colors/black_17 cho text thường   → ✅ colors/text/default
❌ error/primary cho warning         → ✅ warning/primary
❌ primary color cho error text      → ✅ error/primary
❌ Bind variable vào gradient stop   → ✅ Chỉ dùng hex (API limitation)
❌ Spacing/L cho padding card        → ✅ Spacing/M (12px)
❌ Radius/M cho button               → ✅ Radius/XL (24px)
❌ header_default_bold cho body text → ✅ body_default_regular
❌ description_xs cho card title     → ✅ header_default_bold
```
