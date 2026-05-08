# Phase 1 — Wireframe/Spec → Figma-ready JSON

## Core Principle
Phase 1 MUST NOT rely on memory.
Every lookup, mapping, and output must come from:
- Wireframe / spec input
- Registry files (xem danh sách bên dưới)

## Registry files — load khi cần

| Cần gì | Load file |
|---|---|
| Biết DS có component nào | `component-index.md` (đọc đầu tiên, luôn luôn) |
| Props chi tiết của component | `component-detail-{category}.md` |
| Color / spacing / radius / text style keys | `variables-usage-guide.md` |
| Icon keys | `icon-guide.md` |
| Bank logo keys | `bank-logo-guide.md` |
| Code type → DS component | `type-mapping.md` |
| Token path / icon naming | `MAPPING-RULE.md` |
| Layout rules | `LAYOUT-RULE.md` |

---

# HARD GATES

## GATE 0 — REQUIRED READING

Before ANY build logic:
1. Đọc wireframe/spec hoàn toàn
2. Đọc `component-index.md`
3. Scan → detect patterns → apply inline rules
4. Output inventory (Components / Tokens / Text styles / Icons)

If skipped → STOP.

**Inline pattern checks:**

| Detect | Action |
|---|---|
| `renderAs: "compose"` / Body / wrapper | GATE 4 — verify hierarchy preserved |
| `Tag` + `color: "customColor"` | GATE 5 — add `customColorHex` + `customColorNote` inline |
| Button + `iconRight` / `iconLeft` | Note: Phase 2 execute full icon swap + fill rebind |
| `Information` + `state: "info"` | Not in DS → fallback `state=default` + actionable gap note |
| setProperties mixing variant + boolean | Note: Phase 2 phải split thành 2 calls |

---

## GATE 1 — INVENTORY FIRST

MUST output before build:
```
Components:   [full list]
Tokens:       [full list]
TextStyles:   [full list]
Icons (DS):   [full list — DS only]
```

---

## GATE 2 — MAPPING FIRST

MUST convert before lookup:
- token path: `.` → `/`, strip `theme.`
- icon path: `_` → `/` at category boundary, strip size prefix
- component aliases: `Title type=section` → `TitleSection`, `Title type=card` → `TitleCard`

See MAPPING-RULE.md for full rules.

---

## GATE 3 — NO MEMORY BUILD

Forbidden:
- hardcode spacing / color / radius from memory
- recreate hierarchy from memory
- assume previous screen structure

---

## GATE 4 — PARENT HIERARCHY

If input contains `renderAs: "compose"` / wrapper / container / body:
- Parent MUST exist in output
- Children MUST be nested inside parent
- Never flatten

---

## GATE 5 — INLINE OVERRIDE RULE

Tag customColor:
```json
{
  "renderAs": "instance",
  "componentName": "Tag",
  "variants": { "color": "customColor", "size": "small" },
  "customColorHex": "#eb2f96",
  "customColorNote": "Phase 2: set fill Colors/pink_03 vào layer màu trong Tag instance"
}
```

Fallback state gap note — phải có đủ 3 phần:
```json
{
  "severity": "LOW",
  "node": "Information",
  "reason": "Dev dùng state=info nhưng DS chỉ có default/warning/error. Fallback state=default. Phase 2: override fill icon/text sang blue DS nếu cần."
}
```

---

## GATE 6 — MAXIMUM LOOKUP PASSES

3 file reads maximum:
1. `component-index.md` + `component-detail-{category}.md`
2. `variables-usage-guide.md`
3. `icon-guide.md` / `bank-logo-guide.md`

No extra lookup after this phase.

---

## GATE 7 — OUTPUT DIRECTLY

After lookup → WRITE immediately. No extra reasoning loop.
Unknown values → placeholder + inline `_note`.

---

# OUTPUT FORMAT

Mọi node thuộc 1 trong 3 loại:

## `instance` — DS component
```json
{
  "id": "unique-id",
  "renderAs": "instance",
  "componentName": "Button",
  "componentSetKey": "...",
  "defaultVariantKey": "...",
  "variants": { "size": "large", "type": "primary" },
  "booleanProps": { "iconRight#1234:0": false },
  "textProps": { "label#5678:0": "Xác nhận" },
  "sizing": { "w": "FILL", "h": "HUG" }
}
```

## `compose` — frame tự build
```json
{
  "id": "unique-id",
  "renderAs": "compose",
  "name": "Card",
  "layout": { "direction": "VERTICAL", "gap": 12, "padding": 12, "w": "FILL", "h": "HUG", "radius": 12 },
  "fills": "colors/background/surface",
  "children": []
}
```

## `text`
```json
{
  "id": "unique-id",
  "renderAs": "text",
  "content": "Nội dung",
  "textStyleKey": "...",
  "colorKey": "...",
  "maxLines": 2,
  "sizing": { "w": "FILL", "h": "HUG" }
}
```

---

# VALIDATION

```
□ Every compose node preserved (GATE 4)
□ No parent skipped or flattened
□ Every text node has textStyleKey from variables-usage-guide
□ Every DS icon resolved (or skipped with note)
□ Every customColor has inline customColorHex + customColorNote
□ Every gap report entry: [dev intent] + [DS reality] + [Phase 2 action]
□ No memory-based reconstruction
□ Variant props and boolean props NOT mixed in same node
```
