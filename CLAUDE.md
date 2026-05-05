# CLAUDE.md — 毅宇蒙特梭利生醫園托嬰中心 SOP Repository

## Repository Overview

This repository is a **documentation-only** knowledge base containing Standard Operating Procedures (SOPs) for the 毅宇蒙特梭利生醫園托嬰中心 (Yi Yu Montessori Biomedical Infant Care Center). It has no application code, no build system, and no dependencies.

**Primary audience:** Infant care teachers and staff  
**Primary language:** Traditional Chinese (繁體中文)  
**Main file:** `README.md` — the single source of truth for all SOPs

---

## Repository Structure

```
-SOP/
└── README.md     # All SOPs, flowcharts, and policy tables live here
```

There are no subdirectories, config files, package manifests, or scripts. All content is Markdown rendered on GitHub.

---

## Content Organization

`README.md` follows a fixed structure:

1. **Title** — Center name and manual title (H1)
2. **Table of Contents** — Anchor-linked list of all sections
3. **Section 1: Core Principles** (`#principle`) — Legal boundaries, red-line prohibitions, gray-area judgment table, and the emotional rescue (tag-out) protocol
4. **SOP Sections** (`#sop1`, `#sop2`, `#sop3`, …) — Each SOP is a numbered H2 section containing a Mermaid flowchart

### Section Anchor Convention

Every H2 section carries an explicit HTML anchor for the Table of Contents links:

```markdown
## 2. 幼兒爬桌子處置 SOP <a id="sop1"></a>
```

Anchors are: `#principle` for the core principles section, then `#sop1`, `#sop2`, `#sop3`, … incrementally for each SOP.

---

## Mermaid Flowchart Conventions

All SOPs are rendered as `graph TD` (top-down) Mermaid diagrams inside fenced code blocks:

````markdown
```mermaid
graph TD
    A[節點文字] --> B{是否判斷?}
    B -->|是| C[動作]
    B -->|否| D[其他動作]
```
````

**Node shapes used:**
- `[方括號]` — action / step
- `{大括號}` — decision / judgment point
- `(圓括號)` — process / sub-step (used sparingly)

**Edge labels** use the `-->|label|` syntax to annotate decision branches (e.g., `-->|是 - 說明|`).

**Naming:** Node IDs are single uppercase letters (A, B, C, …) assigned sequentially down the flow.

---

## Writing Conventions

- **Language:** All user-facing content is written in Traditional Chinese. Do not switch to Simplified Chinese.
- **Tone:** Professional, clear, and instructional — directed at care staff.
- **Formatting:**
  - Emoji section markers (🛑, ⚖️, 💡, 📚) are intentional and should be preserved.
  - Tables use left-aligned columns with `:---` separators.
  - Bold (`**text**`) is used to highlight key terms, prohibited actions, and critical distinctions.
- **No prose paragraphs inside SOP sections** — SOPs are expressed exclusively as Mermaid flowcharts. Explanatory text belongs in Section 1 (Core Principles) or in a new named subsection, not embedded in SOP flowchart sections.

---

## Adding a New SOP

1. Assign the next anchor ID (e.g., `sop4` if three SOPs already exist).
2. Add the anchor link to the Table of Contents:
   ```markdown
   * [5. 新 SOP 標題](#sop4)
   ```
3. Add the H2 section at the bottom of `README.md`:
   ```markdown
   ## 5. 新 SOP 標題 <a id="sop4"></a>

   ```mermaid
   graph TD
       ...
   ```
   ```
4. Validate the Mermaid syntax before committing — GitHub renders Mermaid natively, but malformed syntax silently breaks diagrams.

---

## Editing Existing SOPs

- **Modifying a flowchart:** Edit only the Mermaid block; do not change section headers or anchors unless renaming the SOP entirely.
- **Renaming a SOP:** Update the H2 heading text, the `<a id>` anchor (if the ID semantics change), and the corresponding Table of Contents entry together in a single commit.
- **Core Principles table (Section 1):** The gray-area judgment table (`| 情境 | ✅ | ❌ | 關鍵差異 |`) should be kept to four columns. Add rows for new scenarios rather than restructuring columns.

---

## Git Workflow

- **Branch:** All changes should be made on a feature branch and merged via pull request. The default branch is `main`.
- **Commit messages:** Write in English, imperative mood, describing what changed (e.g., `Add SOP for sleep refusal behavior`, `Fix mermaid syntax in SOP3`).
- **No generated files:** Do not commit any auto-generated files (exports, PDFs, lock files). This repo is Markdown-only.

---

## What Not to Do

- Do not introduce code files, package managers, or build tooling.
- Do not change the file from `README.md` to any other name — GitHub renders `README.md` automatically on the repo landing page.
- Do not translate content to Simplified Chinese or English without explicit instruction.
- Do not restructure the Table of Contents numbering without renumbering all corresponding section headers and anchors consistently.
