# Component Detail — Navigation
> Header, HeaderSliderBanner, BottomTab, TabHorizontal, TabVertical, TabCard, StepsHorizontal, Pagination

---

## Header

**defaultVariantKey:** `c10bdc16de4135c5e25d6dbcf0bf1e40b82679d8`
**componentSetKey:** `5eec1113dbe5025da4954fec507b45c9cf18d0bf`

**headerType guide:**
| headerType | Dùng khi |
|---|---|
| `default` | Màn đơn giản, title + back + action |
| `animated` | Title animate khi scroll |
| `scrolled` | Đã scroll, header collapsed |
| `extended` | Header lớn, có subtitle |
| `searchAnimated` | Có search bar, animate khi focus |

**inputSearch:** `true` = có search bar | `false` = không

**Context rules:**
```
Flow tài chính (confirm, payment) → headerType=default, inputSearch=false
Màn danh sách có tìm kiếm        → searchAnimated + inputSearch=true
Màn setting/profile              → default hoặc animated
```

**Props:**
| Key | Type | Default |
|---|---|---|
| `Title#3404:0` | TEXT | Title |
| `headerType` | VARIANT | searchAnimated |
| `inputSearch` | VARIANT | true |

**⚠️ SPLIT setProperties:**
```js
inst.setProperties({ "headerType": "default", "inputSearch": "false" });
```

**Layer walk:**
```js
const title      = inst.findOne(n => n.name === "title" && n.type === "TEXT");
const searchText = inst.findOne(n => n.name === "text" && n.type === "TEXT");
const backBtn    = inst.findOne(n => n.name === "BackAction" && n.type === "INSTANCE");
backBtn.visible  = false;
await figma.loadFontAsync(title.fontName);
title.characters = "Chuyển tiền";
```

**validCombinations:**
- `headerType=searchAnimated, inputSearch=true/false`
- `headerType=extended/animated/default/scrolled, inputSearch=false`

---

## HeaderSliderBanner

**defaultVariantKey:** `e0543dfa5eb87965ab826db12d42925f3c423f35`
**componentSetKey:** `89b3d914d374ef31cd68af99e71e449f52e29718`

**Dùng khi:** Banner slide promo/onboarding với pagination dots

**Props:**
| Key | Type | Default |
|---|---|---|
| `paginationType` | VARIANT | black_white |
| `paginationBottom` | VARIANT | 56 |

> Không có TEXT layer. Control qua variant. `paginationBottom` = khoảng cách dots với bottom edge.

**validCombinations:** `paginationType=black_white/number` × `paginationBottom=56/24/8`

---

## BottomTab

**defaultVariantKey:** `49745625832416807149cc42e184742b7bb2bf36`
**componentSetKey:** `95afcb8a7009b4bcfe16a46799b17f59ecc1e3e8`

**Props:**
| Key | Type | Default |
|---|---|---|
| `homeIndicator#1411:128` | INSTANCE_SWAP | 1345:17775 |
| `tabs` | VARIANT | 2 |
| `floatingButton` | VARIANT | false |

**tabs:** 2–5 | **floatingButton:** true = có FAB giữa (chỉ hợp lệ với tabs=3/5)

**Layer walk:**
```js
const tabs   = inst.findAll(n => n.name === "_itemBtmTab");
// tabs[0], tabs[1]... = từng tab item
const title0 = tabs[0].findOne(n => n.name === "title" && n.type === "TEXT");
const icon0  = tabs[0].findOne(n => n.name === "Icon" && n.type === "INSTANCE");
// Swap icon
const swapSlot = icon0.findOne(n => n.type === "INSTANCE");
swapSlot.swapComponent(newComp);
// Badge
const dotBadge   = tabs[0].findOne(n => n.name === "dotBadge");
const labelBadge = tabs[0].findOne(n => n.name === "labelBadge");
dotBadge.visible = true;
```

**validCombinations:**
- `tabs=2/3/4/5, floatingButton=false`
- `tabs=3/5, floatingButton=true`

---

## TabHorizontal

**defaultVariantKey:** `b5180bc001fc6264bc999ff2d4f37c74080c9de4`
**componentSetKey:** `7e069b08a3e4710ac03a42e12157809eeb5b76e5`

**Dùng khi:** Tab ngang chuyển nội dung trong màn (Tất cả / Gửi / Nhận)

**Props:**
| Key | Type | Default |
|---|---|---|
| `type` | VARIANT | 2 tab |
| `icon` | VARIANT | false |

**type:** `2 tab`, `3 tab`, `4 tab`, `tabOverflow`, `overflow`
**icon:** `true` = tab có icon kèm label

**Layer walk:**
```js
const tab1   = inst.findOne(n => n.name === "tab1");
const tab2   = inst.findOne(n => n.name === "tab2");
const title1 = tab1.findOne(n => n.name === "title" && n.type === "TEXT");
const dot1   = tab1.findOne(n => n.name === "BadgeDot");
dot1.visible = true;
```

**validCombinations:**
- `type=2 tab/3 tab/4 tab/tabOverflow, icon=false`
- `type=2 tab/3 tab/overflow, icon=true`

---

## TabVertical

**defaultVariantKey:** `0cb46493ebbe2dfdcab0da9be7e6774f09d91775`
**componentSetKey:** `634e64418ba599673cfaaac2aff197a626f973ce`

**Props:**
| Key | Type | Default |
|---|---|---|
| `type` | VARIANT | overflow |
| `dotSize` | VARIANT | small |

**⚠️ Layer names có nhiều gạch dưới:**
```js
["____tab1____","____tab2____","____tab3____","____tab4____"].forEach(name => {
  const tab   = inst.findOne(n => n.name === name);
  if (!tab) return;
  const title = tab.findOne(n => n.name === "title" && n.type === "TEXT");
  const badge = tab.findOne(n => n.name === "badge");
});
```

**validCombinations:** `type=2 tab/3 tab/4 tab/overflow` × `dotSize=small/large`

---

## TabCard

**defaultVariantKey:** `52da635948aac3a826eff55e9b48acc6a7941a41`
**componentSetKey:** `fab14f07ea8b096edad3533872c20f65792900e1`

**Dùng khi:** Tab dạng card/pill nổi (2-3 options, không scroll)

**Props:**
| Key | Type | Default |
|---|---|---|
| `tabs[0].title#1922:0` | TEXT | Tab title |
| `tabs[1].title#1922:6` | TEXT | Tab title |
| `tabs[2].title#1922:12` | TEXT | Tab title |
| `tabs[0/1/2].showDot#6823:*` | BOOLEAN | False |
| `icon#7391:0` | BOOLEAN | True |
| `type` | VARIANT | tab2Item |
| `activeCard` | VARIANT | 1 |

**Layer walk:**
```js
const tab1   = inst.findOne(n => n.name === "tab1");
const title1 = tab1.findOne(n => n.name === "tab1Title" && n.type === "TEXT");
const icon1  = tab1.findOne(n => n.name === "default" && n.type === "INSTANCE");
icon1.swapComponent(newComp);
```

**validCombinations:**
- `type=tab2Item, activeCard=1/2`
- `type=tab3Item, activeCard=1/2/3`

---

## StepsHorizontal

**defaultVariantKey:** `157328af3df52fd30031f2f554153f40cfbe2916`
**componentSetKey:** `844ccaa3cbf2a8508d44a6c384f0989626a41ff8`

**Dùng khi:** Progress steps rời rạc (Bước 1 → 2 → 3)

**Props:**
| Key | Type | Default |
|---|---|---|
| `step1-4 INSTANCE_SWAP` | INSTANCE_SWAP | (step defaults) |
| `steps` | VARIANT | 4 |
| `size` | VARIANT | large |

**⚠️ "step1" không space, "step 2/3/4" có space:**
```js
const step1  = inst.findOne(n => n.name === "step1");
const step2  = inst.findOne(n => n.name === "step 2");
const step3  = inst.findOne(n => n.name === "step 3");
// Lấy title/description
const content1 = step1.findOne(n => n.name === "content");
const title1   = content1.findOne(n => n.name === "title" && n.type === "TEXT");
const ts1      = step1.findOne(n => n.name === "timestamp" && n.type === "TEXT");
```

**validCombinations:** `steps=3/4` × `size=small/large`

---

## Pagination

**defaultVariantKey:** `39eb14a0bff0dfcfbb1e7e5e0fd292524a01a2ce`
**componentSetKey:** `55d7f6f764963f2940c76e3087215778c048938c`

**Dùng khi:** Dot indicator cho carousel

**Props:**
| Key | Type | Default |
|---|---|---|
| `type` | VARIANT | default |
| `dataLength` | VARIANT | 3 |
| `activeIndex` | VARIANT | 0 |

> Không có TEXT layer. `setProperties()` là đủ.

**type:** `default` (pink dots) | `black_white` | `number` | `scroll`

**validCombinations:** `type=default/black_white/number/scroll` × `dataLength=3/4/5/6` × `activeIndex=0..5`
