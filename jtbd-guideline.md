# JTBD-driven Design Guideline

> Framework phân loại Job To Be Done → mapping sang layout UI.
> Anh Define + Anh Flow đọc file này để thiết kế đúng priority.

---

## Core insight

UI fail không phải vì thiếu feature — mà vì thiếu thứ tự ưu tiên nhận thức.

**Golden rule: 1 Screen = 1 Primary Job.**

---

## JTBD Classification

| Loại | Mục tiêu | Rule cứng |
|---|---|---|
| **Primary** | Lý do user mở màn | Chỉ 1 duy nhất |
| **Secondary** | Hỗ trợ Primary | ≤ 2–3 |
| **Third** | Nice-to-have | Optional |
| **Critical Execution** | Risk / nguy hiểm | Luôn visible, override Primary khi emergency |
| **Critical Info** | Trust / xác minh | Badge nhỏ, không tranh Primary |
| **Supporting** | Business / growth | CHỈ ở Second Layer |

**Decision framework:**
```
IF user mở app vì việc này         → Primary
ELSE IF hỗ trợ trực tiếp Primary  → Secondary
ELSE IF ít dùng                    → Third
ELSE IF liên quan trust / risk     → Critical
ELSE                               → Supporting
```

**Frequency rule:** Frequency cao → Visual Priority cao. Job dùng ít → xuống dưới hoặc ẩn.

---

## Viewport Architecture — 2 Layer

```
[ MAIN LAYER ] ≥ 60% viewport
  Primary Job
  Critical Job
  Secondary Job
  Third Job
─────────────────
[ SECOND LAYER ]
  Supporting (ads, campaign, upsell)
```

---

## Visual Hierarchy — Priority Stack

| Rank | Job | Cách hiển thị |
|---|---|---|
| 1 | Primary | Hero block, typography lớn nhất, CTA solid brand color |
| 2 | Critical Execution | Alert màu đỏ/cam, CTA mạnh, luôn visible |
| 3 | Critical Info | Badge nhỏ (✔ Secure, Verified), màu xanh |
| 4 | Secondary | Button outlined, màu neutral |
| 5 | Third | Text link, font nhỏ, "Xem thêm" |
| 6 | Supporting | Container riêng ở Second Layer |

---

## UI Design Rules theo Job Type

**PRIMARY — Hero Block**
- Vị trí: top / center
- Typography: lớn nhất (header_default_bold hoặc headline)
- CTA: Button primary (solid pink)
- Không cạnh tranh với element khác

**CRITICAL EXECUTION — Emergency**
- Màu: `colors/error/primary` hoặc `colors/warning/primary`
- Luôn visible, không ẩn
- Có thể xuất hiện trên Primary trong trường hợp khẩn cấp

**CRITICAL INFO — Trust signal**
- Tag/Badge nhỏ (✔ An toàn, Đã xác minh)
- Màu: `colors/success/primary` hoặc `colors/interactive/primary`
- Không dùng màu primary (pink) — không tranh Primary Job

**SECONDARY**
- Button: `type=outline` hoặc `type=secondary`
- Màu neutral, giảm saturation
- Không tranh Primary

**THIRD**
- Text link hoặc `Button type=text`
- Font nhỏ (`description_default_regular`)
- Thường nằm dưới hoặc trong "Xem thêm"

**SUPPORTING**
- Chỉ ở Second Layer
- 1 module nổi bật duy nhất
- Còn lại → carousel / tab

---

## Screen Structure Template

```
[ HEADER ]
[ CRITICAL EXECUTION ]  ← nếu có: alert, warning đỏ/cam
[ PRIMARY JOB HERO ]    ← lớn nhất, CTA chính
[ CRITICAL INFO ]       ← badge nhỏ: Secure, Verified
[ SECONDARY JOB ]       ← action phụ
[ THIRD JOB ]           ← text links
────────────────────────
[ SUPPORTING ZONE ]     ← banner, campaign (Second Layer)
```

---

## JTBD Brief Template (output cho team)

```
SCREEN: [Tên màn]

PRIMARY JOB:    [job chính]
CRITICAL JOB:
  Execution:    [nếu có]
  Information:  [nếu có]
SECONDARY JOB:  [job phụ]
THIRD JOB:      [job nice-to-have]
SUPPORTING:     [business/campaign]

LAYOUT:
  Main Layer (60%+): [Primary + Critical + Secondary]
  Second Layer:      [Supporting]

NOTES:
  - Tránh competing CTA
  - Supporting không chen Main
```

---

## Design Checklist (Review trước khi approve)

**JTBD clarity:**
- Có đúng 1 Primary?
- Secondary có hỗ trợ Primary không?
- Có job nào "không liên quan nhưng nằm trên cao"?

**Visual hierarchy:**
- Mắt nhìn vào đâu đầu tiên?
- Có competing CTA không?
- Supporting có lấn Main không?

**Cognitive load:**
- Quá nhiều block ngang hàng?
- Nhiều màu mạnh cùng lúc?
- Nhiều CTA cùng cấp?

→ Có bất kỳ câu nào "Có" = FAIL

---

## Anti-patterns hay gặp

| Anti-pattern | Root cause | Fix |
|---|---|---|
| Ads đặt giữa màn hình | Business override UX | Đẩy xuống Second Layer |
| Nhiều CTA cùng prominence | Không phân loại JTBD | Giữ 1 Primary, còn lại giảm prominence |
| Supporting chen vào Main | Không tách Layer | Tạo Second Layer riêng |
| Header user khi confirm payment | Sai context | Dùng header title |

---

## Business vs UX Balance

| Muốn | Cách đúng |
|---|---|
| Push campaign | Đẩy xuống Second Layer |
| Increase CTR | Không phá Primary |
| Upsell | Sau khi user hoàn thành Primary Job |
