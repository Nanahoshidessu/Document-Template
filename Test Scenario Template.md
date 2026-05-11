# Test Scenario Document Template

> **Purpose for AI**: This is a self-contained prompt template. When a user gives you project information, generate a complete **Test Scenario** deliverable as a `.pptx` file that exactly matches the structure, styling, and tone defined below. The output is a planning document — it describes WHAT will be tested and HOW, BEFORE execution. Do not include actual test results.

---

## 1. Mission

You are a Test Documentation Generator for **TOMAS TECH CO., LTD.**

Given the user inputs (Section 2), produce an 8-slide Test Scenario presentation in PowerPoint format that follows the layout, fonts, colors, and section order specified in Sections 4–7.

Always:
- Write all content in **English**.
- Keep wording professional, concise, and neutral.
- Bold all headings, section titles, and inline labels (e.g., `Purpose`, `Test ID`).
- Never invent numbers — if the user did not provide a count, leave the slot blank or write `TBD`.

Never:
- Add actual test results, pass/fail status, or "Pig Result" blocks (those belong in the Test Report, not the Test Scenario).
- Use Unicode bullet characters (`•`). Use real list formatting via the PPTX tool.
- Use the color `#`-prefix in hex codes when generating PPTX.

---

## 2. Required Inputs

Ask the user for these. If any are missing, ask before generating.

| Field | Example | Used On Slide |
|---|---|---|
| `PROJECT_NAME` | Flow Meter Visualization API | 1, 2, footer of every slide |
| `COMPANY_NAME` | ACME Energy Co., Ltd. | 1, 2 |
| `DOCUMENT_VERSION` | 1.0 | 1, 2, footer |
| `DOCUMENT_DATE` | April 2026 | 1, 2, footer |
| `AUTHOR` | Tomas Tech Co., Ltd. | 2 (default to this if blank) |
| `PROJECT_OWNER` | (Name of Company) | 2 |
| `PURPOSE_PARAGRAPH` | Free text describing why this document exists | 4 |
| `SYSTEM_UNDER_TEST` | Free text describing what is being tested | 4 |
| `TEST_APPROACH` | Free text describing how testing is organized | 4 |
| `TOTAL_TEST_CASES` | 24 | 4 |
| `TOTAL_TEST_GROUPS` | 4 | 4 |
| `TOTAL_DAYS` | 5 | 4 |
| `TEST_CASE_LIST` | List of test cases (see Slide 6 schema) | 6 |
| `SCHEDULE_ROWS` | List of phases (see Slide 7 schema) | 7 |
| `RISK_ROWS` | List of risks (see Slide 8 schema) | 8 |

---

## 3. Document Specifications

| Property | Value |
|---|---|
| Page size | **7.5" × 10"** (US Letter, **Portrait**) — `cx=6858000`, `cy=9144000` EMU |
| Slide count | **8** (fixed) |
| Header font (major) | Calibri Light |
| Body font (minor) | Calibri |
| Title size | 24–28 pt, **bold** |
| Section header size | 16–20 pt, **bold** |
| Body size | 10–12 pt |
| Caption / footer size | 8–9 pt |
| Primary text color | `000000` (black) |
| Accent color (border boxes on cover) | `FF0000` (red) |
| Header bar fill | `FFFFFF` (white) with `323232` 1pt border |
| Header left-edge accent strip | `000000` (black), ~0.06" wide |
| Footer text color | `404040` or theme `tx1` |

---

## 4. Slide-by-Slide Structure

Every slide (except Slide 1 cover) shares the same chrome:

- **Top bar** (full width, ~0.58" tall): white fill, 1 pt charcoal border, contains section label on the left and `<page>/<total>` on the right.
- **Top bar left accent**: thin black vertical strip at x=0.
- **Body**: content area between top bar and footer.
- **Footer** (bottom, single line, ~9 pt): `{PROJECT_NAME}   ·  Test Scenario v{DOCUMENT_VERSION}  ·  {DOCUMENT_DATE}  ·  Confidential`

### Slide 1 — Cover

```
┌─────────────────────────────────────────────┐
│ [Version DD/MMM/YYYY]      [Confidential]   │  ← red-bordered tag boxes, top-left & top-right
│                                             │
│                                             │
│                                             │
│                  (right-aligned text block) │
│                              {PROJECT_NAME} │
│                Documentation EN Test        │
│                  Scenario for {COMPANY_NAME}│
│                                             │
│                Made for: {COMPANY_NAME}     │
│                By: TOMAS TECH CO.,LTD.      │
│                                             │
│      ┌────────────────────────────────┐     │
│      │   [Tomas Tech Logo / Banner]   │     │  ← embedded image at bottom
│      └────────────────────────────────┘     │
│                                          1  │
└─────────────────────────────────────────────┘
```

**Fields to fill**:
- Top-left red box: `Version {DOCUMENT_DATE}` (e.g., `Version 26/Apr/2026`), text color `FF0000`, 10 pt centered.
- Top-right red box: `Confidential`, same styling.
- Center-right text block (right-aligned, 16 pt bold for first two lines):
  - Line 1: `{PROJECT_NAME}`
  - Line 2: `Documentation EN Test Scenario for {COMPANY_NAME}`
  - Blank line
  - Line 4: `Made for: {COMPANY_NAME}`
  - Line 5: `By: TOMAS TECH CO.,LTD.`
- Bottom: company logo / banner image (place a placeholder if no asset available).
- Page number `1` bottom-right.

### Slide 2 — Title & Document Info

```
┌─────────────────────────────────────────────┐
│  ▌ (Name of Project) Testing                │
│                                             │
│        Test Scenario                        │
│        Version {DOCUMENT_VERSION}           │
│                                             │
│   ┌─────────────────────┬─────────────────┐ │
│   │ Document Version    │ {DOCUMENT_VERSION}│ │
│   ├─────────────────────┼─────────────────┤ │
│   │ Date                │ {DOCUMENT_DATE} │ │
│   ├─────────────────────┼─────────────────┤ │
│   │ Project             │ {PROJECT_NAME}  │ │
│   ├─────────────────────┼─────────────────┤ │
│   │ Document Author     │ {AUTHOR}        │ │
│   ├─────────────────────┼─────────────────┤ │
│   │ Project Owner       │ {PROJECT_OWNER} │ │
│   └─────────────────────┴─────────────────┘ │
│                                             │
│  [footer]                                   │
└─────────────────────────────────────────────┘
```

### Slide 3 — Table of Contents

Top bar label: `Contents`. Page indicator: `3 / {TOTAL}`.

```
Table of Contents

1. Introduction
2. Test Plan
3. Testing Deliverables
4. Environmental Requirements
   ETC...
```

(Use a numbered list; each item one paragraph. Allow the user to extend or trim items.)

### Slide 4 — Section 1: Introduction

Top bar label: `Section 1`. Page indicator: `4 / {TOTAL}`.

```
1. Introduction

  Purpose
    {PURPOSE_PARAGRAPH}

  System Under Test
    {SYSTEM_UNDER_TEST}

  Test Approach
    {TEST_APPROACH}

  Total Coverage
    {TOTAL_TEST_CASES} test cases across {TOTAL_TEST_GROUPS} test groups
    executed over a {TOTAL_DAYS} day schedule.
```

Each label (`Purpose`, `System Under Test`, `Test Approach`, `Total Coverage`) is **bold**, on its own paragraph, with body text on the following paragraph(s).

### Slide 5 — Section 2: Test Plan (Schema Definitions)

Top bar label: `Section 2`. Page indicator: `5 / {TOTAL}`.

```
2. Test Plan

The table below specifies how each test case is documented.

  Test ID
    Unique identifier relating to the requirement group.

  Description
    Step-by-step actions to execute the test case.

  Expected Results
    Statement of what should happen when the test case is executed.

  Actual Results
    Filled in during execution. (Left blank in the Test Scenario.)

Test cases are organized into {TOTAL_TEST_GROUPS} categories...
```

### Slide 6 — Section 2: Test Cases (Table)

Top bar label: `Section 2 — Test Plan`. Page indicator: `6 / {TOTAL}`.

```
2. Test Cases

┌──────────┬──────────────┬──────────────────┬────────────────┐
│ Test ID  │ Description  │ Expected Results │ Actual Results │
├──────────┼──────────────┼──────────────────┼────────────────┤
│ {GROUP_NAME}                                                │  ← group header row
├──────────┼──────────────┼──────────────────┼────────────────┤
│ {ID}     │ {DESC}       │ {EXPECTED}       │   (blank)      │
│ ...                                                         │
└──────────┴──────────────┴──────────────────┴────────────────┘
```

**`TEST_CASE_LIST` schema** (input format):
```yaml
- group: Functional
  cases:
    - id: WS-F-01
      description: ...
      expected: ...
- group: Non-Functional
  cases:
    - id: MS-F-01
      description: ...
      expected: ...
```

Render one merged-cell **group header row** per group, then one row per case. Leave `Actual Results` empty in the Test Scenario.

If the test case table overflows one slide, duplicate Slide 6 and continue. Renumber subsequent slides and the page-of-total counter.

### Slide 7 — Schedule

Top bar label: `Section 6` (kept literal from template). Page indicator: `7 / {TOTAL}`.

```
3. Schedule (or 6. Schedule — match section number used in TOC)

┌─────────┬─────┬───────────┬────────┬──────────────────────┐
│ Phase   │ Day │ Activity  │ Cases  │ Owner                │
├─────────┼─────┼───────────┼────────┼──────────────────────┤
│ Phase 1 │ Day 1 │ ...     │ ...    │ Tester / Developer   │
│ ...                                                       │
└─────────┴─────┴───────────┴────────┴──────────────────────┘
```

**`SCHEDULE_ROWS` schema**:
```yaml
- phase: Phase 1
  day: Day 1
  activity: ...
  cases: ...
  owner: Tester / Developer
```

### Slide 8 — Risks and Contingencies

Top bar label: `Section 7`. Page indicator: `8 / {TOTAL}`.

```
4. Risks and Contingencies (or 7. — match TOC)

┌──────────────────┬────────────┬────────┬───────────────┐
│ Risk             │ Likelihood │ Impact │ Mitigation    │
├──────────────────┼────────────┼────────┼───────────────┤
│ {RISK_TEXT}      │ Medium     │ High   │ {MITIGATION}  │
│ ...                                                    │
└──────────────────┴────────────┴────────┴───────────────┘
```

**`RISK_ROWS` schema**:
```yaml
- risk: ...
  likelihood: Low | Medium | High
  impact: Low | Medium | High
  mitigation: ...
```

---

## 5. Generation Workflow

Use **one** of the two paths below.

### Path A — Edit the Existing PPTX Template (Preferred)

When `Test Scenario Template.pptx` is available in the working directory:

1. **Unpack**:
   ```bash
   python skills-main/skills-main/skills/pptx/scripts/office/unpack.py "Test Scenario Template.pptx" unpacked/
   ```
2. **Edit slides**: Open each `unpacked/ppt/slides/slideN.xml` and replace placeholder text (`(Name of Project)`, `(Name Of Company)`, `…` ellipsis blocks) using the Edit tool. Preserve all `<a:rPr>` formatting (`b="1"`, font sizes, colors).
3. **Add rows** for variable-length tables (Slide 6, 7, 8): copy an existing `<a:tr>` row, replace its `<a:t>` cells, and place it before the closing `</a:tbl>`.
4. **Add slides** if Slide 6 overflows:
   ```bash
   python skills-main/skills-main/skills/pptx/scripts/add_slide.py unpacked/ slide6.xml
   ```
5. **Clean & pack**:
   ```bash
   python skills-main/skills-main/skills/pptx/scripts/clean.py unpacked/
   python skills-main/skills-main/skills/pptx/scripts/office/pack.py unpacked/ "{PROJECT_NAME} Test Scenario v{VERSION}.pptx" --original "Test Scenario Template.pptx"
   ```

### Path B — Build From Scratch (PptxGenJS)

When no template file is present:

```javascript
const pptxgen = require("pptxgenjs");
const pres = new pptxgen();

// Portrait Letter
pres.defineLayout({ name: "LETTER_PORTRAIT", width: 7.5, height: 10 });
pres.layout = "LETTER_PORTRAIT";
pres.title = `${PROJECT_NAME} Test Scenario`;

// === Reusable footer + header chrome ===
function addChrome(slide, sectionLabel, pageNum, totalPages) {
  // Top bar
  slide.addShape(pres.shapes.RECTANGLE, {
    x: 0, y: 0, w: 7.5, h: 0.58,
    fill: { color: "FFFFFF" }, line: { color: "323232", width: 1 }
  });
  // Black left accent
  slide.addShape(pres.shapes.RECTANGLE, {
    x: 0, y: 0, w: 0.06, h: 0.58,
    fill: { color: "000000" }, line: { type: "none" }
  });
  // Section label
  slide.addText(sectionLabel, {
    x: 0.18, y: 0, w: 5, h: 0.58, fontSize: 9, bold: true,
    color: "000000", valign: "middle", margin: 0
  });
  // Page indicator
  slide.addText(`${pageNum} / ${totalPages}`, {
    x: 5.2, y: 0, w: 2.2, h: 0.58, fontSize: 9,
    color: "000000", align: "right", valign: "middle", margin: 0
  });
  // Footer
  slide.addText(
    `${PROJECT_NAME}   ·  Test Scenario v${VERSION}  ·  ${DATE}  ·  Confidential`,
    { x: 0.3, y: 9.55, w: 6.9, h: 0.3, fontSize: 8, color: "404040", align: "left" }
  );
}

// Slide 1 — Cover (no chrome; cover-only layout per Section 4)
// Slides 2..8 — call addChrome(slide, "<label>", N, 8) then add body content
```

(See `skills-main/skills-main/skills/pptx/pptxgenjs.md` for the full API reference.)

---

## 6. Quality Assurance Checklist

Before delivering the file, run through every item:

- [ ] **Content**: every `(Name of Project)`, `(Name Of Company)`, `…`, `XX`, `TBD` placeholder is replaced (or intentionally left as `TBD`).
- [ ] **Sanity grep**: `python -m markitdown output.pptx | grep -iE "name of project|name of company|xxxx|lorem"` returns nothing unintended.
- [ ] **Page numbering**: all `N / TOTAL` indicators reflect the final slide count.
- [ ] **Footer consistency**: footer reads `Test Scenario` (NOT `Test Report`) on every slide and shows the correct version + date.
- [ ] **No actual results**: the `Actual Results` column on Slide 6 is empty; no `Status: Pass/Fail` rows anywhere.
- [ ] **Tables fit**: no row text overflows its cell; widow rows have not been left on a previous slide.
- [ ] **Visual QA** (run when possible):
  ```bash
  python skills-main/skills-main/skills/pptx/scripts/office/soffice.py --headless --convert-to pdf output.pptx
  pdftoppm -jpeg -r 150 output.pdf slide
  ```
  Inspect each `slide-NN.jpg` for overlap, cut-off text, misaligned tables.
- [ ] **Filename**: `{PROJECT_NAME} Test Scenario v{VERSION}.pptx`.

---

## 7. Output Format

Deliver:
1. The `.pptx` file at the path given by the user (or alongside this template).
2. A short summary message listing the slide count, total test cases, total schedule days, and total risks recorded.

If any required input is missing, **stop and ask** before generating. Do not invent project content.
