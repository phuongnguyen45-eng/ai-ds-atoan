# Component Index — MoMo Design System

> Đọc file này TRƯỚC khi build bất kỳ UI nào.
> Mỗi dòng = 1 component. Cột "Note/Slots" là critical — quyết định dùng 1 mình hay compose.
> Cần props chi tiết → load đúng file `component-detail-{category}.md`.

---

## Cách dùng

```
1. Tìm component theo tên hoặc category
2. Đọc "Dùng khi" → match requirement?
3. Đọc "Note/Slots" → đủ 1 mình hay cần compose?
4. Lấy defaultVariantKey → importComponentByKeyAsync(key)
5. Cần props chi tiết → load detail file tương ứng
```

**Import code:**
```js
const comp = await figma.importComponentByKeyAsync("{defaultVariantKey}");
const inst = comp.createInstance();
```

---

## NAVIGATION

| Component | Dùng khi | KHÔNG dùng khi | Note / Slots | defaultVariantKey |
|---|---|---|---|---|
| **Header** | Mọi màn cần nav bar (title + back + action) | Bottom sheet, modal custom | `headerType`: default/animated/extended/searchAnimated/scrolled. `inputSearch`: true/false. Self-contained, không compose thêm | `c10bdc16de4135c5e25d6dbcf0bf1e40b82679d8` |
| **HeaderSliderBanner** | Banner có slide + pagination (promo, onboarding) | Header navigation thông thường | Không có TEXT layer. Control qua variant. Không compose | `e0543dfa5eb87965ab826db12d42925f3c423f35` |
| **BottomTab** | Navigation tab dưới cùng màn hình | Navigation trong bottom sheet | `tabs`: 2-5. `floatingButton`: true/false cho FAB giữa | `49745625832416807149cc42e184742b7bb2bf36` |
| **Pagination** | Dot indicator cho carousel/slideshow | Navigation chính | Không có TEXT. Control qua variant | `39eb14a0bff0dfcfbb1e7e5e0fd292524a01a2ce` |
| **StepsHorizontal** | Progress steps dạng ngang (step 1/2/3) | Progress bar liên tục → dùng ProgressBar | Không compose thêm | `157328af3df52fd30031f2f554153f40cfbe2916` |
| **TabHorizontal** | Tab ngang chuyển nội dung trong màn (Tất cả / Gửi / Nhận) | Bottom navigation → dùng BottomTab | Scroll ngang nếu nhiều tab | `b5180bc001fc6264bc999ff2d4f37c74080c9de4` |
| **TabVertical** | Tab dọc bên trái, nội dung bên phải | Layout không đủ chiều cao | Ít dùng hơn TabHorizontal | `0cb46493ebbe2dfdcab0da9be7e6774f09d91775` |
| **TabCard** | Tab dạng card/pill nổi (vd: loại thẻ) | Filter nhiều option → dùng Chip | 2-3 tab, không scroll | `52da635948aac3a826eff55e9b48acc6a7941a41` |

---

## INPUT / FORM

| Component | Dùng khi | KHÔNG dùng khi | Note / Slots | defaultVariantKey |
|---|---|---|---|---|
| **Input** | Nhập text 1 dòng thông thường (tên, địa chỉ, email) | Nhập số tiền / SĐT / OTP / text dài | State: default/active/typing/filled/error/disabled. leadingIcon + trailingIcon slots | `1fc6bd87b9081a4cfc4ec3d338d90a14484a8fa0` |
| **InputMoney** | Nhập số tiền VND, tự format | Nhập text, SĐT, số tài khoản | `trailing=icon/text` cho currency picker. State: default→error khi invalid amount | `ffdbc976e30ec9e2ac5cff6a1ea50fef8fea4975` |
| **InputTextArea** | Nhập text nhiều dòng (ghi chú, nội dung CK) | Nhập 1 dòng → dùng Input | `floatingIcon` slot. `counter` text "0/300". Không có trailing/leading icon | `b85159e4ebdc4b089edc174607f60306c2c2ce03` |
| **InputSearch** | Search bar tìm kiếm | Search trong Header → dùng Header searchAnimated | `hasColorBG=true` cho nền màu. Thường dùng trong màn search riêng | `d7b19ac9287453bcc71d1e0e82742a15a0447f0c` |
| **InputDropDown** | Input có dropdown chọn option (tỉnh/thành, loại tài khoản) | Chọn nhiều option → dùng CheckBox list | Không phải select — là input với dropdown assist | `6f3a7ea349bf5a6ad1a7a6661e0426bf252ac885` |
| **InputPhoneNumber** | Nhập số điện thoại, có format tự động | Nhập số khác → dùng Input | Country code prefix slot. Không compose thêm | `ac2c3ea8761cc2695e84df9dbc41963d31cf6add` |
| **InputOTP** | Nhập mã OTP (4-6 ô riêng biệt) | Nhập code dạng text → dùng Input | ⚠️ Label layer tên có emoji `✏️-Label`. Không tự set từng ô | `b41ac067a907e9dc12f8f4e70dac38fbb1105921` |
| **AutoComplete** | Input có gợi ý kết quả real-time (tìm tên, địa chỉ) | Dropdown tĩnh → dùng InputDropDown | `maxItemShow`: 3/4/5. Không tự compose dropdown | `8efc0efa952861a32503ab2a0f9354cba02b38b3` |
| **CheckBox** | Multi-select (chọn nhiều item trong list) | Single select → dùng Radio. Toggle → dùng Switch | Compose trong list row. Không standalone | `ac78b9f64174e07d1298bfe791fa1f16e75a685c` |
| **Radio** | Single select bắt buộc chọn 1 trong N | Multi-select → dùng CheckBox | Compose trong list row. Không standalone | `dd133c7c2ee8f35e4ee4fa36491f1f723b3881d3` |
| **Switch** | Toggle on/off 1 setting | Multi-select → dùng CheckBox. Binary choice trong form → dùng Radio | Self-contained. Không có label slot — compose với Text bên ngoài | `0a2d14efc585e63d6fdde8212cd59c9a38868563` |
| **Slider** | Chọn giá trị trong range (âm lượng, mức rủi ro) | Chọn từ list options → dùng Radio/CheckBox | Single thumb. Compose với min/max labels bên ngoài | `6a1507a68a1ae6ca6e2d9a38d3715774af4562b0` |
| **Ranger** | Chọn range (từ giá → đến giá, date range) | Single value → dùng Slider | Dual thumb. Compose với min/max value display | `34131b72edb59a2895ef2fca5f4d56fe13d46454` |
| **Stepper** | Tăng/giảm số lượng (số người, số lượng) | Nhập số tự do → dùng Input | Display số ở giữa. Không compose thêm | `47d68d04a1c3726fe8bad17a507d9cb6da936657` |
| **DateTimePicker** | Chọn ngày/giờ dạng wheel picker | Calendar view → dùng Calendar | Inline component. Self-contained | `4e64adbf3575bba7e6df65dfb33ce870d6d52a4b` |
| **Calendar** | Chọn ngày dạng calendar grid | Quick date picker → dùng DateTimePicker | `mode`: unselected/singleDate/doubleDate. `isShowLunar`: có hiện âm lịch | `86d38d07a34b7c8730421c96164b6d1efd8753b1` |
| **PIN** | Nhập mã PIN (4-6 chữ số, ẩn) | OTP hiển thị ô rõ → dùng InputOTP | Không tự set từng ô. Self-contained | `fa741aad58998a10fb34c8413e29d5ea403e4ce1` |

---

## DISPLAY

| Component | Dùng khi | KHÔNG dùng khi | Note / Slots | defaultVariantKey |
|---|---|---|---|---|
| **Avatar** | Hiển thị người dùng (ảnh / initials) | Logo tổ chức → dùng Logo. App icon → Image | `size`: 24/32/40/48/56/72. `rounded`: true=circle, false=square. Initials set qua variant `image=false`. `showIconMomo` badge slot | `afcc4511ca60a539f233bc4097773c38c4ceb240` |
| **Badge** | Counter số trên icon (thông báo chưa đọc) | Status label → dùng Tag. Dot chỉ có/không → dùng BadgeDot | `backgroundColor`: orange/red. ⚠️ Label layer tên là **"4"** (không phải "label") | `ff3c7d1a6ffd8e942d107cd99e664c556c3a6110` |
| **BadgeDot** | Dot nhỏ chỉ có thông báo mới (không cần số) | Có số → dùng Badge | Chỉ VARIANT `size`. Không có TEXT. `layoutPositioning=ABSOLUTE` + append cuối | `68cd26175a42d2901c61fc8e0061faaa7efd8388` |
| **BadgeRibbon** | Ribbon góc (vd: "Mới", "Hot") | Status inline → dùng Tag | Absolute position, append cuối parent | `196ae774fb08e8c89f0de47dd218f99b582ed1d4` |
| **Chip** | Filter pill, chọn/bỏ chọn (interactive) | Status display readonly → dùng Tag. CTA → dùng Button | `selected`: false/true. `iconLeft/Right` slots swappable. ⚠️ Label layer tên **"Filter"** | `1185362bf4c87b362e14e89ecdd941ae701e6db3` |
| **Tag** | Label trạng thái readonly (Thành công, Đang xử lý) | Interactive filter → dùng Chip | `color=customColor` cần override fill thủ công → `Colors/pink_03`. Không interactive | `8e983886a095c09cdf50dbeb41c22d312961f355` |
| **TitleCard** | Tiêu đề của Card (bên trong card) | Tiêu đề section/page → dùng TitleSection | Max 2 dòng. Có action slot (chevron right) | `ee0289dc5d7ff6b0600a38fe6012903d95ffd555` |
| **TitleSection** | Tiêu đề của Section (ngoài card) | Tiêu đề trong card → dùng TitleCard | Max 2 dòng. Có action slot | `d4924ce336e2f7757c187f1338815bd05a4f64c8` |
| **Information** | Thông báo inline có context (warning/error/info trong flow) | Lỗi global sau API call → dùng Popup/Toast | `state`: default/warning/error. ⚠️ KHÔNG có `state=info` trong DS — fallback default | `36909dc455726410527406e8b68693047381617c` |
| **TrustBanner** | Banner "Thanh toán an toàn" / trust signal | Thông báo lỗi → dùng Information/Toast | Self-contained. Không compose | `4867b0ed38cb28ad07876856ca25d99a70c1b638` |
| **Collapse** | Accordion ẩn/hiện nội dung | Tab chuyển nội dung → dùng TabHorizontal | `expandDefault`: false/true | `d86cdc45093fc38cf3abbb942b3527dc971632b0` |
| **Logo** | Logo ngân hàng, tổ chức tài chính | Avatar người dùng → dùng Avatar | Import bank logo theo tên: `vietcombank/icon`, `techcombank/icon`... | `bd42e0e1ec952104d07efef21d19edc06aea801f` |
| **Rating** | Đánh giá sao (review dịch vụ) | Progress/score → dùng ProgressBar | `star`: 1-5 | `80200bbfbe71edad26953a416c3954d38c01a038` |

---

## ACTION

| Component | Dùng khi | KHÔNG dùng khi | Note / Slots | defaultVariantKey |
|---|---|---|---|---|
| **Button** | CTA chính/phụ của màn hình | Icon-only → IconButton. FAB → FloatingButton. Filter → Chip | `type`: primary/secondary/outline/tonal/text/danger/disabled. `size`: small/medium/large. `iconLeft/Right` slots. ⚠️ SPLIT setProperties: variant trước, boolean sau | `8896d46f5db1e82d5202b49e829493275ad7fd9b` |
| **IconButton** | Action chỉ cần icon (share, copy, bookmark) | Cần label → dùng Button. FAB → FloatingButton | ⚠️ Icon swap 2 tầng: `iconWrapper → default slot → swapComponent` | `dfbd7ad3f75bdf89ef3dd1b2d6e76d875bf5a592` |
| **FloatingButton** | FAB nổi trên màn hình (action chính global) | Action trong flow → dùng Button | `layoutPositioning=ABSOLUTE`. Append cuối cùng | `861881fe545d4083c8195e310ae875320afdfd80` |
| **Swipe** | Swipe to confirm action nguy hiểm (xóa, chuyển lớn) | Action thông thường → dùng Button | Thay thế cho confirm popup khi muốn prevent accidental tap | `4ea325912265af80aa8e54a01b465ee8d6c34232` |
| **Uploader** | Upload file/ảnh từ user | Display ảnh → dùng Image frame | Có preview state sau khi upload | `24cabfeca320238739a71ec01214ed06beb60ac9` |

---

## FEEDBACK

| Component | Dùng khi | KHÔNG dùng khi | Note / Slots | defaultVariantKey |
|---|---|---|---|---|
| **Toast** | Feedback thoáng qua sau action (2-3 giây, tự dismiss) | Lỗi cần đọc kỹ → Information. Lỗi cần action → Popup | `type`: success/error/warning/info. Floating — KHÔNG append vào body flow | `c1cb65c2b7df403c6256e963509bf76a65bf3ca7` |
| **Popup** | Lỗi/confirm cần user action để dismiss | Feedback nhanh → Toast. Warning inline → Information | `type`: confirm/alert/info. Dùng khi: API call fail, action không thể undo, cần confirm | `fa5895e77dcbd08f745bceeb2b215a68586ce44e` |
| **Tooltip** | Giải thích thêm khi user hover/tap vào icon "?" | Thông báo lỗi → Information. Alert → Popup | Floating, gắn với trigger element | `320a27fa2045950ad573db75a10ca7645dadd219` |
| **Spinner** | Loading indicator inline (nhỏ, trong component) | Loading toàn màn → Loader | Append trong Button khi loading. Không standalone | `eb3e3e3ae0d089648b40d01cff0f6244f1a268b4` |
| **Loader** | Loading toàn màn hoặc section lớn | Loading nhỏ inline → Spinner | `type`: default/color. Center screen | `7546d1f246a672de464e63ad0da696c1a516b6d6` |
| **ProgressBar** | Progress liên tục (upload, download, load) | Step rời rạc → StepsHorizontal | Standalone. Không compose | `49585d941e3c622597119721d23f1ff95ce80884` |
| **ProgressInfoHorizontal** | Thông tin progress dạng ngang có label | Progress đơn giản → ProgressBar | Có label + value display | `cfd39510d88e98ad86b0420a3d7d507e6242c365` |
| **ProgressInfoVertical** | Thông tin progress dạng dọc có label | Progress đơn giản → ProgressBar | Có label + value display | `8e4a78ed09eaa209b6d17c829342efcf33541359` |
| **SuggestAction** | Gợi ý action tiếp theo (empty state CTA, onboarding hint) | CTA chính → Button | ⚠️ Standalone component, không có SET. Import bằng key trực tiếp | `95f0a225e24e18d2efe13c4511a1dd87603843e1` |

---

## FOUNDATION

| Component | Dùng khi | KHÔNG dùng khi | Note / Slots | defaultVariantKey |
|---|---|---|---|---|
| **Icon** | Render icon DS trong UI | Logo ngân hàng → Logo. Ảnh → Image | `size`: 16/20/24/28/32/40/48/56. Swap icon source: `findOne(INSTANCE) → swapComponent`. Rebind fill sau swap | `8465579373703d4fee3b2f232cb76f84554728cd` |
| **Divider** | Đường kẻ ngang tách nội dung | Khoảng trắng → dùng spacing. Border → dùng stroke | ⚠️ `importComponentByKeyAsync` có thể null → fallback dùng `importComponentSetByKeyAsync` | `2aa49d0632a3c05a1fd6fe62f65bdb7ef8a6ad6f` |
| **Empty** | Empty state khi không có data (list rỗng, no result) | Loading → Loader. Error → Information/Popup | Có illustration + text + optional CTA slot | `6839027d9f50918ac1020873acf8c3e5d0fa7979` |

---

## QUICK DECISION — Feedback/Alert

> Đây là case hay bị chọn sai nhất:

```
User nhập số tiền < 1.000đ (validation client-side)
→ InputMoney state=error + helper text
→ KHÔNG dùng Toast hay Popup

API trả lỗi "số dư không đủ" sau khi submit
→ Popup (cần user dismiss, có thể có action "Nạp tiền")
→ KHÔNG dùng Information (vì không inline với input nào)

Chuyển tiền thành công
→ Toast type=success (tự dismiss)
→ Hoặc màn Success riêng nếu flow quan trọng

Xác nhận hủy giao dịch (không thể hoàn tác)
→ Popup type=confirm ("Bạn có chắc muốn hủy?")
→ KHÔNG dùng Toast (user cần confirm)

Thông tin phụ cần giải thích (phí giao dịch là gì?)
→ Tooltip gắn với icon "?"
→ KHÔNG dùng Popup (quá nặng)

Cảnh báo tài khoản sắp hết hạn (trong flow)
→ Information state=warning (inline, trong card)
→ KHÔNG dùng Toast (cần đọc kỹ, không tự dismiss)
```

---

## Detail files

| File | Cover |
|---|---|
| `component-detail-navigation.md` | Header, BottomTab, TabHorizontal, TabVertical, TabCard, StepsHorizontal, Pagination, HeaderSliderBanner |
| `component-detail-input.md` | Input, InputMoney, InputTextArea, InputSearch, InputDropDown, InputPhoneNumber, InputOTP, AutoComplete, CheckBox, Radio, Switch, Slider, Ranger, Stepper, DateTimePicker, Calendar, PIN |
| `component-detail-display.md` | Avatar, Badge, BadgeDot, BadgeRibbon, Chip, Tag, TitleCard, TitleSection, Information, TrustBanner, Collapse, Logo, Rating |
| `component-detail-action.md` | Button, IconButton, FloatingButton, Swipe, Uploader |
| `component-detail-feedback.md` | Toast, Popup, Tooltip, Spinner, Loader, ProgressBar, ProgressInfoH/V, SuggestAction |
| `component-detail-foundation.md` | Icon, Divider, Empty |
