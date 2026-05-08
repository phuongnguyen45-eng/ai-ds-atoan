# Icon Guide — MoMo Design System

> 409 UI icons + reaction icons. Mỗi icon dùng qua Icon component wrapper.

---

## Cách dùng

```js
// 1. Import Icon wrapper
const iconComp = await figma.importComponentByKeyAsync("8465579373703d4fee3b2f232cb76f84554728cd");
const iconInst = iconComp.createInstance();
iconInst.setProperties({ "size": "24" }); // 16/20/24/28/32/40/48/56

// 2. Import icon source (dùng key từ bảng bên dưới)
const sourceComp = await figma.importComponentByKeyAsync("{iconKey}");

// 3. Swap vào slot
const swapSlot = iconInst.findOne(n => n.type === "INSTANCE");
swapSlot.swapComponent(sourceComp);

// 4. Rebind fill (bắt buộc sau swap)
const colorV = await figma.variables.importVariableByKeyAsync("{colorKey}");
swapSlot.findAll(n => n.type === "VECTOR" || n.type === "BOOLEAN_OPERATION").forEach(v => {
  if (v.fills?.[0]?.type === "SOLID")
    v.fills = [figma.variables.setBoundVariableForPaint({...v.fills[0]}, "color", colorV)];
});
```

**Color keys hay dùng:**
```
colors/text/default  → c911d0a3ce09c0ba43ba1d5e9d2d24505eef546c  (icon thường)
colors/primary       → 7cda033edad5c82a4c6bc40656b4ed0ff43e7959  (icon active/brand)
colors/text/hint     → 603755126f004ff23b4eba4bf141f122bf8a2f3b  (icon disabled/placeholder)
Colors/black_01      → 48bb0f3fad578a37ba43574610975f47626daf1e  (icon trên nền tối)
colors/error/primary → a416fe6291a046c32a92cdc0640091f9cdda3ba4  (icon lỗi)
```

---

## Size guide

| Size | Dùng cho |
|---|---|
| `16` | Icon inline trong text, badge |
| `20` | Icon nhỏ trong chip, tag |
| `24` | **Default** — icon trong list row, button |
| `28` | Icon trong bottom tab |
| `32` | Icon medium trong card |
| `40` | Icon lớn trong feature item |
| `48` | Icon header, empty state |
| `56` | Icon hero, onboarding |

---

## ARROW — Điều hướng, di chuyển

| Icon | Key | Dùng khi |
|---|---|---|
| `arrow/arrow-back` | `5c89982b3a2b2609ce30db649a14b8e4672fa835` | Back button trong header |
| `arrow/arrow-down` | `0727eb98c1eae094727d75eb8800cb3a5dffa513` | Kéo xuống, expand |
| `arrow/arrow-next` | `96afcb99284f5ad3b9c807d6ce0808283f8bf96b` | Next step, forward |
| `arrow/arrow-top` | `fccc5e4c7857fc4543e489e4e9cb7b4915af27e8` | Scroll to top |
| `arrow/chevron_down` | `739e094c7912b617e1cc535239ed8df03f4ac9d1` | Dropdown trigger, accordion open |
| `arrow/chevron_down_small` | `89e46b6c288f7500bbd728afb92984761cdb1cbe` | Nhỏ hơn, dùng inline |
| `arrow/chevron_left` | `b3fe88417c4db23f4d6752e923e884fda5990ed8` | Quay lại, previous |
| `arrow/chevron_left_small` | `0db8a871b8e26563e894218e49edd8e68320828c` | Nhỏ hơn |
| `arrow/chevron_right` | `4c377883175f09620089e282be0f7fb2f9e21de6` | Xem thêm, next item, row trailing |
| `arrow/chevron_right_small` | `70d6ad7d18c4a329a8eba04608cda5e2aac9e58f` | Trailing nhỏ trong list row |
| `arrow/chevron_up` | `9aba58599ebb5dcbf7062524a48e45f14c3642bf` | Collapse, scroll up |
| `arrow/chevron_up_small` | `94adb9e21155fd38ca0c6139f73f7a93657369ad` | Nhỏ hơn |
| `arrow/refresh_ccw` | `e81623faf3c17c1283d0a99b19f5980929bc4c7c` | Refresh, reload |
| `arrow/refresh_ccw_alert` | `a5e17ef1339b6db74d70156fcc5089475237b01d` | Refresh có cảnh báo |
| `arrow/rotate_ccw` | `39b997cb995156fecc8e6ca2671b4b0e50f0046e` | Undo, quay lại trạng thái cũ |
| `arrow/rotate_cw` | `631952a3ff2fab230dde7880f13e449607ee2b51` | Redo |
| `arrow/undo` | `0d15300bc6ab8947591cf73f74dbc7332efb1173` | Hoàn tác |
| `arrow/redo` | `4aec585e47c044797f31343560e5df31399107fd` | Làm lại |
| `arrow/arrow_bold_reply` | `6f1309fe67bdd60f7115d1aaad49bce5ea5347a4` | Trả lời, reply |
| `arrow/diagonals` | `95e6430178423642a064caff71f72e31d345192c` | Phóng to/thu nhỏ, resize |

---

## BASIC — Thao tác chung

| Icon | Key | Dùng khi |
|---|---|---|
| `basic/home` | `1dbd2a2ff3a33d55859d9e7309856c01845554f4` | Tab home, về trang chủ |
| `basic/account` | `5f6e490c38896ba07494052ef2bc94a8261493c9` | Profile, tài khoản người dùng |
| `basic/setting` | `cd1b637d46623df26aad5fd3283b90c9d8279ac4` | Cài đặt |
| `basic/copy` | `d2f9a19c77f49b3d840a58ab68a8f9a7bf8faded` | Sao chép, copy to clipboard |
| `basic/delete` | `e8aa6dff6398f6f6e6ff9bd64d602e10627a1008` | Xóa item |
| `basic/filter` | `b648618cff97e3783304aa0ed0e65e5fd1caa8df` | Bộ lọc |
| `basic/flag` | `95d103d16b6bb2638398e0147c234bab0f4d71e1` | Đánh dấu, báo cáo |
| `basic/person` | `de805e13585540a5f91127980b89cff621eae657` | Người dùng đơn |
| `basic/person_add` | `e49e134d133a27f0b04cef6a773c20ead7ef7288` | Thêm người dùng, kết bạn |
| `basic/person_group` | `4f54f73df786500ca83d774e4a7d220dad212d7f` | Nhóm, team |
| `basic/person_check` | `7f02504b29e4534b0aa6f4106d26f788bad10197` | Xác minh tài khoản, approved |
| `basic/person_block` | `ab94ab7693d0ac0d30970eac2e40fef7e355493b` | Chặn người dùng |
| `basic/search` | — | Tìm kiếm (dùng navigation/search) |
| `basic/sort_a_z` | `1d4d0028c8c602e6721844b0e4ec4d01a5790bd1` | Sắp xếp A-Z |
| `basic/sorting` | `3cc56e0fb998b33e2a4e72947f4b2162dcd35303` | Sắp xếp tùy chỉnh |
| `basic/chart` | `bb06b7bfcc7435f7572655fc22a30987a5a43058` | Biểu đồ, thống kê |
| `basic/chart_up` | `bb5373f32c1a1c80c7da5774689996dab71dce72` | Tăng trưởng tích cực |
| `basic/chart_down` | `91547a7dfb20347ca3b0b53c394dd01097e63dda` | Giảm, âm |
| `basic/ticket` | `2e80375cf13784260f6b27f640784b25f3baa72b` | Vé, voucher (outline) |
| `basic/ticket_full` | `daa89cd5a4d7824df745c37ea2c9436c66c76930` | Vé, voucher (filled) |
| `basic/ticket_star` | `65057b93f37475a1c16d8b553b96cc6936f4783e` | Vé ưu đãi (outline) |
| `basic/ticket_star_full` | `fc5f38ebd8c467897ef7cc4303fade2b6ac39ee8` | Vé ưu đãi (filled) |
| `basic/support_24h` | `bdcf1cdc8ca72db354bdbe2d19ccf5c19fee4003` | Hỗ trợ 24/7 |
| `basic/power` | `96726d018636da544ee99863defe4443abb00231` | Tắt, đăng xuất |
| `basic/sun` | `6799d37aed6b42de701b654bd856ad21a159fa44` | Light mode, brightness |
| `basic/Moon` | `33a0e7e0d3175ac2d294e2db477966a31d5943d2` | Dark mode |
| `basic/options` | `722c4d1f54ac857307c7a37dd44668d685f5af53` | Tùy chọn, more options |
| `basic/pubic` | `9e381587c91f20e3a8019dff585efcdca1a0c0e6` | Công khai, public |
| `basic/pubic_off` | `7d44fd0afa6e2d54dafb54a0c4a0b2f7684df629` | Riêng tư, private |
| `basic/duplicate` | `b1a1e5e63ef017f79529d02d6517d30f254f14e7` | Nhân bản, duplicate |

---

## CHAT — Nhắn tin, phản hồi

| Icon | Key | Dùng khi |
|---|---|---|
| `chat/comment` | `bf7d552fd035b38cdca393658b717ea3b0933092` | Bình luận (outline) |
| `chat/comment_checked` | `febd2064893bb7117d4c8105ce2808558f74fa81` | Đã đọc, confirmed |
| `chat/comment_alert` | `df93248fd42965cef7c33edffe139553be148dd0` | Thông báo mới trong chat |
| `chat/comment_empty` | `7d58e69faf6f0a939ac50890fb91a7a1d1d982f2` | Chưa có tin nhắn |
| `chat/comment_plus` | `8b55636c0d76c30e478a831ee887400022d2460b` | Thêm bình luận, compose |
| `chat/q_and_a` | `ee455b36cea1cd98453c17674ed1371b2b53e69a` | FAQ, hỏi đáp |
| `chat/sent` | `0d84159f9072cdf0dc2e70cf66bd6ec0323121e2` | Đã gửi |
| `chat/back_space` | `78ab79a9262e09ab64217382789abf385fd9ad6c` | Xóa ký tự (bàn phím) |

---

## CONNECTION — Kết nối, chia sẻ

| Icon | Key | Dùng khi |
|---|---|---|
| `connection/share` | `2399e7195d82dd357e1086699d9cc6a396dbd8cc` | Chia sẻ |
| `connection/share_2` | `c9b624199a58efda019ee8667cc59be352056f21` | Chia sẻ (variant 2) |
| `connection/link` | `944da2017b0dcca1c7e342ded1da9877abfc754a` | Copy link, liên kết |
| `connection/link_disable` | `f8068724a10d526da015a8a39d61ed17f720b0cb` | Link đã hủy |
| `connection/mail` | `10d1da817046fbf0878174e0141919d4950fdd9f` | Email |
| `connection/wifi` | `31fbcc5a09471b9e91e4a0f2dbcb21903e50d40b` | Wifi, kết nối mạng |
| `connection/wifi_no` | `5aefde11254a6989afbd3ef1957f942d2ec9b250` | Mất kết nối |
| `connection/bluetooth` | `728adcdc0a0f2d4b88be53e94f634200372e9af1` | Bluetooth |
| `connection/broadcast` | `0a5069345767822f03ab69653dae33d767eff3f8` | Phát sóng, live |

---

## FILE — Tài liệu, quản lý file

| Icon | Key | Dùng khi |
|---|---|---|
| `file/edit` | `7b48ac8db82b22bd2df10d4152b297bc028b5c26` | Chỉnh sửa |
| `file/edit_in_box` | `55f20dfd871fc29211695ede83c06dca3c869fe3` | Chỉnh sửa trong hộp |
| `file/clipboard_note` | `00b14efe791524aa39410efbf42e97fe8fdd275c` | Ghi chú, nhắc nhở |
| `file/clipboard` | `7815852ec6554280c9035b62751838c5df255233` | Clipboard, copy |
| `file/clipboard_checked` | `84fe2e35732a55cf3f64b4aba3fb34747f1f8be4` | Task hoàn thành |
| `file/download` | `1b2df7af565835d8d90853bb61ee492ed3c9efce` | Tải xuống |
| `file/upload` | `6b8ff4d24bd73fd5641dfe1e9633dac07f9c945c` | Tải lên |
| `file/scan` | `d1db0dd9f979b9ff3b9478b495659657da55d5f5` | Quét mã QR, scan |
| `file/search` | `2c1fab05cc27901a277c22210e81b8086976e26f` | Tìm trong file |
| `file/file` | `c0e247a9aeb3066499745a4f3448759431a371ff` | File thông thường |
| `file/folder` | `c0fece19dc5a1c21f2b32c0a8d8143f7a5b32116` | Thư mục |
| `file/cloud_upload` | `f8396b77897190c7ab717396e51160b01940240b` | Upload lên cloud |
| `file/cloud_download` | `b3a6a8d2bc9007a522b3c5100825f3a89eee7aab` | Download từ cloud |
| `file/pin` | `a1af6c939ba8229c7eb0ca77bece0407c7b52b78` | Ghim |
| `file/unpin` | `816110af98d9fed775aa35e12c2ed3b47180809f` | Bỏ ghim |
| `file/paperclip` | `17a740b681762fba8005d8c71d8f70da04fba685` | Đính kèm |
| `file/delete` | `46de9bb3bed2177fac7dde0e79b1598b6fcb0766` | Xóa file |
| `file/text` | `316406418fc9679774b215d753f255fc5efb4eb5` | Text file, nội dung |
| `file/briefcase` | `477efa828d8e477df66549075e567d471539431c` | Công việc, doanh nghiệp |
| `file/checked` | `e13359659e014d45655c5ad4c13c26ee8be6f400` | File đã xử lý xong |

---

## FINANCE — Tài chính, thanh toán

| Icon | Key | Dùng khi |
|---|---|---|
| `finance/wallet` | `6ff976ddc4c046bbc4a6213ab7a77c2bfddc0a61` | Ví tiền, số dư |
| `finance/cash` | `697e5e111bdad70f7600bc0f26af29445828be5f` | Tiền mặt |
| `finance/credit_card` | `02d727b386614b04e4044bb2a36d174cf2d9e8ee` | Thẻ tín dụng |
| `finance/card_1` | `4cf7b02f8c3c2786f40416360f10a0c2088f4cf5` | Thẻ (style 1) |
| `finance/card_2` | `236e95c19dfcf601acb24375720d1484406c013d` | Thẻ (style 2) |
| `finance/card_visa` | `355a99c211054d1578b2b9d41a24e4341158cb30` | Thẻ Visa |
| `finance/card_master` | `48745f5caec4b8602447114ca864c18219912860` | Thẻ Mastercard |
| `finance/card_jcb` | `82889ab010d40f4b05a3239b8f4615f5923569f1` | Thẻ JCB |
| `finance/atm` | `1ac35157fd75d3b34f23f89a0f3d55422629a822` | Cây ATM |
| `finance/safe` | `51b8f206fc55355276d28b0e7a8fcf9629aae823` | Két an toàn, bảo mật tài sản |
| `finance/saving` | `0c947e90337fe6714c3481e150569e1bcd94013d` | Tiết kiệm, piggy bank |
| `finance/paypass` | `8e49b8e2486491134360f1aed524302b64d82ee3` | NFC, contactless |
| `finance/visa` | `dd38327d02445e16b35db294714fa5e92544fec1` | Logo Visa |
| `finance/master` | `43767927280712e7c51cb024a9ba0dbc3b2fd6bf` | Logo Mastercard |
| `finance/jcb` | `b7acdafafc4eb78f873656a459c58d5038218227` | Logo JCB |

---

## NAVIGATION — Điều hướng UI

| Icon | Key | Dùng khi |
|---|---|---|
| `navigation/close` | `44eb1dd5ca3d7d2228192783c5b2640246159617` | Đóng, dismiss (X button) |
| `navigation/close_circle` | `c6df4f20b4710dee49689e157ba4c2f02978bc76` | Xóa trong input field (outline) |
| `navigation/close_circle_full` | `4a07099c887d5e210eb28882c29a7c030f4cab7e` | Xóa trong input field (filled) |
| `navigation/menu` | `a5c904e46ac70ab13715c2130964d93eec4d3e00` | Hamburger menu, side nav |
| `navigation/minus` | `640cc824bf7a33e607aec733e4e1f21624a07077` | Giảm số lượng, collapse |
| `navigation/more_horiz` | `8a6534f5cae31716903b6a3061e1d604fd9ec027` | More options ngang (•••) |
| `navigation/more_vert` | `edfc4daa9632e3407c30cddd694dc354083855c1` | More options dọc (⋮) |
| `navigation/plus` | `7bdda74194c0ffda47ea0162f18ff00b151ff59a` | Thêm, tạo mới |
| `navigation/plus_circle` | `c069b29f1501a79421ebdc1749bfde67e0b0b427` | Thêm trong circle |
| `navigation/search` | — | Tìm kiếm (query thêm nếu cần) |

---

## REACTION — Cảm xúc

| Icon | Key | Dùng khi |
|---|---|---|
| `reaction/heart` | `2cfb148fb230ae098e52e394a54cc5034f822a32` | Yêu thích (outline) |
| `reaction/heart_full` | `b240aeb072750847b08af5289f58ab69eb75eff8` | Yêu thích (filled, đã like) |

> ⚠️ KHÔNG nhầm với `reaction/reaction_heart` (key khác, library khác).

---

## QUICK REFERENCE — Icon hay dùng nhất trong MoMo

| Use case | Icon | Key |
|---|---|---|
| Back button | `arrow/arrow-back` | `5c89982b3a2b2609ce30db649a14b8e4672fa835` |
| Row trailing | `arrow/chevron_right` | `4c377883175f09620089e282be0f7fb2f9e21de6` |
| Row trailing nhỏ | `arrow/chevron_right_small` | `70d6ad7d18c4a329a8eba04608cda5e2aac9e58f` |
| Dropdown trigger | `arrow/chevron_down` | `739e094c7912b617e1cc535239ed8df03f4ac9d1` |
| Close / dismiss | `navigation/close` | `44eb1dd5ca3d7d2228192783c5b2640246159617` |
| Clear input | `navigation/close_circle_full` | `4a07099c887d5e210eb28882c29a7c030f4cab7e` |
| More options | `navigation/more_horiz` | `8a6534f5cae31716903b6a3061e1d604fd9ec027` |
| Thêm/Tạo mới | `navigation/plus` | `7bdda74194c0ffda47ea0162f18ff00b151ff59a` |
| Search | `navigation/search` | (query thêm) |
| Home tab | `basic/home` | `1dbd2a2ff3a33d55859d9e7309856c01845554f4` |
| Account tab | `basic/account` | `5f6e490c38896ba07494052ef2bc94a8261493c9` |
| Cài đặt | `basic/setting` | `cd1b637d46623df26aad5fd3283b90c9d8279ac4` |
| Copy | `basic/copy` | `d2f9a19c77f49b3d840a58ab68a8f9a7bf8faded` |
| Xóa | `basic/delete` | `e8aa6dff6398f6f6e6ff9bd64d602e10627a1008` |
| Chia sẻ | `connection/share` | `2399e7195d82dd357e1086699d9cc6a396dbd8cc` |
| Ví | `finance/wallet` | `6ff976ddc4c046bbc4a6213ab7a77c2bfddc0a61` |
| Scan QR | `file/scan` | `d1db0dd9f979b9ff3b9478b495659657da55d5f5` |
| Ghi chú | `file/clipboard_note` | `00b14efe791524aa39410efbf42e97fe8fdd275c` |
| Chỉnh sửa | `file/edit` | `7b48ac8db82b22bd2df10d4152b297bc028b5c26` |
| Refresh | `arrow/refresh_ccw` | `e81623faf3c17c1283d0a99b19f5980929bc4c7c` |
| Like | `reaction/heart` | `2cfb148fb230ae098e52e394a54cc5034f822a32` |
| Like filled | `reaction/heart_full` | `b240aeb072750847b08af5289f58ab69eb75eff8` |

---

> **Note:** Bộ DS còn nhiều categories chưa list đầy đủ (gadgets, logistics, maps, media, notifications, phone_call, security, shopping, time, travel).
> Khi cần icon không có trong bảng này → dùng `search_design_system` để tìm thêm.
