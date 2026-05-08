# Phase 2 — Figma-ready JSON → Figma

## Core Principle
Phase 2 EXECUTES only.
Never rebuild from memory. Never reinterpret. Never flatten hierarchy.

---

## ⚠️ BUILD FLOW BẮT BUỘC — đọc trước khi làm bất cứ điều gì

```
STEP A — Build: kéo instance + fill content
  → Import DS component đúng defaultVariantKey
  → Set variant → boolean → text (đúng thứ tự)
  → KHÔNG bind variable / spacing token ở bước này

STEP B — Evaluate: screenshot → đánh giá như end-user
  → Visual:  alignment, spacing, có gì lệch không?
  → UX:      flow rõ chưa? element có conflict không? state có đúng không?
  → Tính tổng spacing cộng dồn nếu nhiều layer padding/gap lồng nhau
  → Phát hiện và ghi nhận mọi vấn đề TRƯỚC khi báo cáo

STEP C — Report: báo cáo CEO + chờ confirm

STEP D — Bind: CEO OK → mới bind DS variables
  → color fill, radius, spacing, text style → bind token
```

**KHÔNG được bind variable trước khi CEO confirm visual — đây là lỗi nghiêm trọng.**

## Registry files — load khi cần

| Cần gì | Load file |
|---|---|
| Component props / layer names | `component-detail-{category}.md` |
| Variable keys để bind | `variables-usage-guide.md` |
| Icon keys + swap flow | `icon-guide.md` |
| Bank logo keys | `bank-logo-guide.md` |

---

# STARTUP — READ ONCE

**Step 1 — Đọc Figma-ready JSON hoàn toàn**

Output JSON TRACE trước bất kỳ use_figma call nào:
```
Screen (375px, NONE layout)
└── Header
└── Body (compose VERTICAL, gap:12, padding:12)
    ├── SectionA
    ├── CardB
    └── ...
└── BottomTab
```

Body / compose / container → MUST exist in Figma. No exceptions.

**Step 1b — DUPLICATE EXISTING UI (bắt buộc)**

CEO sẽ cung cấp link Figma chứa UI gốc. Flow bắt buộc:

```js
// 1. Lấy node ID từ link Figma (CEO cung cấp)
const sourceFrame = await figma.getNodeByIdAsync("SOURCE_NODE_ID");

// 2. Duplicate frame gốc
const duplicate = sourceFrame.clone();

// 3. Đặt kế bên frame gốc (cách 40px)
duplicate.x = sourceFrame.x + sourceFrame.width + 40;
duplicate.y = sourceFrame.y;

// 4. Rename để phân biệt
duplicate.name = sourceFrame.name + " — New";

// 5. Append vào cùng parent
sourceFrame.parent.appendChild(duplicate);

// → Build tất cả changes lên `duplicate`, KHÔNG động vào sourceFrame
```

**Rules:**
- KHÔNG modify `sourceFrame` gốc — chỉ build trên `duplicate`
- Nếu CEO không cung cấp link → hỏi trước khi làm bất cứ điều gì
- Node ID lấy từ URL Figma: `figma.com/design/{fileKey}/...?node-id={NODE_ID}`

**Step 2 — Scan JSON, detect triggers**

| Detect | Rule |
|---|---|
| button + `iconRight/iconLeft` | RULE — BUTTON ICON FLOW |
| `renderAs: "compose"` / Body / wrapper | RULE — COMPOSE PRESERVATION |
| any frame creation | RULE — AUTO LAYOUT AXIS |
| swapComponent | RULE — SWAP VALIDATION |
| Tag `color=customColor` | RULE — TAG CUSTOM COLOR |
| ImageHolder | RULE — IMAGE INSERTION |
| DS component text props | RULE — TEXT LAYER WALK |
| Button setProperties | RULE — SETPROPERTIES SPLIT |
| Divider | RULE — DIVIDER IMPORT |
| Frame kích thước cố định | RULE — FIXED FRAME SIZING |
| IconButton icon swap | RULE — ICONBUTTON SWAP |
| frame muốn children stretch | RULE — NO STRETCH ENUM |

**Step 3 — PRE-FLIGHT**
```
□ JSON TRACE output complete
□ All compose/container nodes identified
□ All icon requirements identified
□ No values hardcoded from memory
```

---

# BLOCKING RULES — If any fails → STOP BUILD

## RULE — COMPOSE PRESERVATION
`renderAs: "compose"` → MUST create real frame. Never append children directly to screen.

## RULE — AUTO LAYOUT AXIS
`resize()` ALWAYS first, then sizing modes.
```js
frame.resize(w, h);
frame.primaryAxisSizingMode = "AUTO";   // VERTICAL
frame.counterAxisSizingMode = "FIXED";
```

## RULE — FIXED FRAME SIZING
Frame có kích thước explicit → KHÔNG set `layoutSizingHorizontal = "HUG"`.
```js
frame.resize(44, 44);
frame.primaryAxisSizingMode = "FIXED";
frame.counterAxisSizingMode = "FIXED";
```

## RULE — CHILD FILL IN FIXED PARENT
```js
parent.appendChild(child);
child.layoutSizingVertical = "FILL";
```

## RULE — NO STRETCH ENUM
`counterAxisAlignItems = "STRETCH"` không tồn tại. Dùng `FILL` trên child sau appendChild.

## RULE — NONE LAYOUT PARENT
`layoutMode = NONE` → children dùng x/y trực tiếp. Never `layoutPositioning = "ABSOLUTE"`.

## RULE — SETPROPERTIES SPLIT
```js
// Step 1 — variants trước
inst.setProperties({ "size": "large", "type": "primary" });
// Step 2 — booleans sau
const iLk = Object.keys(inst.componentProperties).find(k => k.startsWith("iconLeft"));
if (iLk) inst.setProperties({ [iLk]: false });
```

## RULE — SETPROPERTIES GUARD
```js
const iLk = Object.keys(bp).find(k => k.startsWith("iconLeft#"));
if (iLk) ovr[iLk] = false; // guard trước khi dùng
```

## RULE — BUTTON ICON FLOW
1. Enable boolean prop
2. Find slot inside iconRight/iconLeft frame
3. `slot.swapComponent(targetComp)`
4. Verify `slot.mainComponent?.key === targetKey` → retry nếu mismatch
5. Rebind fills (xem icon-guide.md cho color keys)

## RULE — SWAP VALIDATION
```js
slot.swapComponent(comp);
if (slot.mainComponent?.key !== targetKey) { /* retry */ }
// Rebind fills ngay sau swap
```

## RULE — ICONBUTTON SWAP (2 tầng)
```js
const iconWrapper = inst.findOne(n => n.name === "icon" && n.type === "INSTANCE");
const sourceSlot  = iconWrapper.findOne(n => n.type === "INSTANCE");
sourceSlot.swapComponent(targetComp);
```

## RULE — TEXT LAYER WALK
```js
const t = inst.findOne(n => n.type === "TEXT" && n.name === "title")
       || inst.findOne(n => n.type === "TEXT" && n.name === "Title")
       || inst.findOne(n => n.type === "TEXT");
```

## RULE — DIVIDER IMPORT
```js
let comp = await figma.importComponentByKeyAsync(defaultVariantKey);
if (!comp) {
  const set = await figma.importComponentSetByKeyAsync(componentSetKey);
  comp = set.children.find(c => c.name === "type=default, useMargin=false");
}
```

## RULE — TAG CUSTOM COLOR
```js
const colorV = await figma.variables.importVariableByKeyAsync(
  "13ef3b5ac71518899ec491befb672649b645cd07" // Colors/pink_03
);
tagInst.fills = [figma.variables.setBoundVariableForPaint(
  { type: "SOLID", color: { r:0, g:0, b:0 }, opacity: 1 }, "color", colorV
)];
```

## RULE — IMAGE INSERTION
```js
// Never use upload_assets(nodeId)
// Step 1: upload → imageHash
// Step 2:
const imgHolder = card.findOne(n => n.name === "ImageHolder");
imgHolder.fills = [{ type: "IMAGE", scaleMode: "FILL", imageHash: "abc123" }];
```

---

# POST-BUILD VALIDATION

```
□ Hierarchy matches JSON TRACE
□ Every compose node exists as real Figma frame
□ Body exists (if JSON has Body)
□ All icon swaps verified (slot.mainComponent.key checked)
□ All fills rebound after swap
□ No default text remains ("Label", "Button", "Title")
□ No hardcoded values
□ ICON_VERIFY_SWEEP passed
```

---

# ICON VERIFY SWEEP

```js
const iconSetKey    = "0faab90bfa965d70faaf4da7c035f714d812f6de";
const defaultSrcKey = "1445:52180";
const issues = [];
const iconInsts = screen.findAll(n =>
  n.type === "INSTANCE" && n.mainComponent?.parent?.key === iconSetKey
);
for (const inst of iconInsts) {
  const slot = inst.findOne(n => n.type === "INSTANCE");
  if (!slot) { issues.push({ id: inst.id, issue: "no slot" }); continue; }
  if (slot.mainComponent?.key === defaultSrcKey)
    issues.push({ id: inst.id, issue: "not swapped" });
  const unbound = slot.findAll(n => n.type === "VECTOR" || n.type === "BOOLEAN_OPERATION")
    .filter(v => v.fills?.[0]?.type === "SOLID" && !v.fills[0].boundVariables?.color);
  if (unbound.length) issues.push({ id: inst.id, issue: `${unbound.length} fills unbound` });
}
return { total: iconInsts.length, issues };
// issues = [] → screenshot. issues có entries → fix trước.
```
