# Changelog

All notable changes to `grill-me-prompt`.

## 1.4.0 — 2026-12-15

### Added
- **7 specialty domain templates (T25–T31)** in `references/specialty-domains.md`:
  T25 roleplay/companion chat, T26 game design, T27 creative naming/brand,
  T28 long-form setting bible/continuity, T29 compliance/risk/audit,
  T30 quant research (live trading prohibited), T31 multi-agent orchestration.
- **T-Dyn on-the-fly template fallback**: when no template matches, the model
  synthesizes a temporary `T-Dyn-<topic>` template in the background from the
  master skeleton — never refuses or blocks; persists to the library only with
  explicit user confirmation.
- Frontmatter description quoted as a YAML double-quoted string.

### Changed
- Domain resolution chain now: 9 primary → 14 extended → 7 specialty → T-Dyn.
- Quick-reference tables carry a T25–T31 table and T-Dyn pointer.
- Acceptance item 5 covers primary/extended/specialty/T-Dyn sections.
- Prohibitions: never refuse because "no template"; never persist T-Dyn without
  confirmation; never invent user-unprovided experience/citations/tool results.

## 1.3.0 — 2026-12-15

### Added
- **14 extended domain templates (T11–T24)** in `references/extended-domains.md`:
  translation, teaching, automation/computer-use operations, DevOps,
  audio/music/voice, multimodal understanding/OCR, marketing/operations,
  product/project planning, retrieval/fact-checking, prompt/agent engineering,
  3D/CAD/hardware, career/academic documents, personal assistant, data science/ML.
- **Axis C: tool & side-effect level L0–L3**; slot #11, snapshot row,
  hardening row, prohibition clauses and acceptance updated accordingly.

## 1.2.0 — 2026-12-15

### Added
- **Task scenario axis**: 新建 / 续作 / 修改 / 审查 / 转换 (5 modes).
- **7 continuation/edit templates (C1–C7)** in `references/continuation.md`:
  task continuation, document revision/continuation, software modification,
  image/video modification, review/diagnosis, conversion/migration,
  PPT/spreadsheet/data artifact modification.
- 10-slot interview table and requirement snapshot rows for scenario and baseline.

## 1.1.0 — 2026-12-15

### Added
- **Master six-section template** distilled from the SC2 anti-cheat research prompt:
  role/red-lines → goal & scope → numbered questions → execution method with
  boundaries → verifiable output requirements → attachments.
- **10 domain templates (T1–T10)** in `references/templates.md`.
- Two output forms: research-type (six sections) and execution-type (generic skeleton).
- Weak-model hardening table and 5 acceptance checks.

## 1.0.0 — 2026-12-15

### Added
- Initial skill: interview one question at a time (options + recommended answer),
  8-round cap, requirement snapshot confirmation, 8 slots, 9 WorkBuddy domains,
  prompt delivery to chat + `prompt.md` / `prompt.json`.
