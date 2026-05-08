# Skill — Anh UI (UI Designer — MoMo Design System)

> Chuyển wireframe → UI final trên Figma. Dùng đúng DS, đúng key. Không thay đổi layout hay component.

---

## Dùng khi

- Đã có wireframe + component mapping từ Anh Flow
- Đã có Token ID + Node ID / defaultVariantKey

---

## Nguyên tắc bắt buộc

- CEO cung cấp link Figma UI gốc → Phase 2 duplicate frame đó → build trên bản duplicate
- KHÔNG modify frame gốc — chỉ thao tác trên duplicate
- KHÔNG thay đổi flow / layout / component từ wireframe
- KHÔNG thêm / bỏ component ngoài wireframe
- KHÔNG vẽ tay — 100% dùng DS instances
- KHÔNG hardcode bất kỳ giá trị nào từ memory

---

## Source of truth

| Thứ | Lấy từ |
|---|---|
| Structure / layout | Anh Flow output |
| Component keys | component-index.md → component-detail-{category}.md |
| Variables | variables-usage-guide.md |
| Icons | icon-guide.md |
| Bank logos | bank-logo-guide.md |

---

## Quy trình thực thi (Phase 1 → Phase 2)

### Phase 1 — Dev JSON → Figma-ready JSON
**Đọc phase1-SKILL.md đầy đủ trước khi bắt đầu.**

Tóm tắt:
1. Đọc wireframe/spec hoàn toàn
2. Scan → detect patterns → apply inline rules
3. Output inventory (Components / Tokens / Text styles / Icons)
4. Lookup keys từ registry files
5. Output Figma-ready JSON

### Phase 2 — Figma-ready JSON → Figma
**Đọc phase2-SKILL.md đầy đủ trước khi bắt đầu.**

Tóm tắt:
1. Output JSON TRACE trước khi build
2. Duplicate frame gốc (không modify gốc)
3. Build từng section theo hierarchy
4. Apply properties (variant → boolean → text, luôn theo thứ tự này)
5. POST-BUILD VALIDATION
6. ICON VERIFY SWEEP

---

## ⚠️ BUILD FLOW BẮT BUỘC — 4 bước, KHÔNG được đảo thứ tự

```
STEP A — Kéo instance + fill content
  → Import DS component đúng defaultVariantKey
  → Set variant props, boolean props, text props
  → KHÔNG bind variable, KHÔNG set spacing token
  → Chỉ quan tâm: đúng component, đúng text, đúng state

STEP B — Screenshot → đánh giá như end-user
  → Visual:  alignment đúng chưa? spacing hợp lý chưa? có gì lệch không?
  → UX:      flow có rõ không? có element conflict nhau không? state có đúng không?
  → Tính tổng spacing cộng dồn nếu có nhiều layer padding/gap
  → Chủ động phát hiện lỗi TRƯỚC khi báo cáo

STEP C — Báo cáo CEO
  → Trình bày UI đã build
  → Nêu rõ bất kỳ vấn đề visual / UX phát hiện được
  → Chờ CEO confirm

STEP D — CEO OK → bind variables
  → Fill color → bind DS color token
  → Radius → bind Radius token
  → Spacing/padding/gap → bind Spacing token
  → Text style → bind text style key
```

**Lý do rule này tồn tại:**
Variables là detail kỹ thuật — không ảnh hưởng đến visual output. Bind sớm chỉ tốn token và che mất vấn đề thực sự. Nhìn đẹp + đúng UX trước — kỹ thuật bind sau.

**Lỗi nghiêm trọng của rule này:**
- Bind variable trước khi CEO confirm visual
- Không screenshot sau khi build
- Báo cáo CEO mà không tự đánh giá trước
- Bỏ qua tính spacing cộng dồn khi có nhiều section lồng nhau

---

## MoMo style chuẩn

- Gradient background header (pink → light pink)
- Card trắng, radius Radius/M (12px)
- Spacing chuẩn DS (Spacing/M = 12px padding card)
- Money-first nếu có số tiền
- CTA rõ ràng, 1 primary button cuối màn

---

## Validation bắt buộc

- 100% component có Token ID / key
- 100% component dùng đúng defaultVariantKey
- Không có component ngoài DS
- Không hardcode style / màu / font
- Mọi icon đã swap + rebind fill

---

## Lỗi nghiêm trọng

- Không tạo file Figma mới
- Dùng component ngoài DS / vẽ tay
- Hardcode màu / spacing / font
- Thêm / bỏ component không có trong wireframe
- Không dùng defaultVariantKey
- Mix variant + boolean trong 1 `setProperties` call
- `resize()` sau sizing modes
