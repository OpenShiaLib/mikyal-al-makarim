# Source QA — mikyal-al-makarim (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 31 |
| blocks | 17568 |
| source → extracted chars | 1,721,826 → 1,722,459 (-0.037% lost) |
| print page markers | 1163 |
| footnote refs / bodies | 3429 / 3408 |

## Blocking (0)

- none

## Warnings (6)

- duplicate chapter title x2: اشارة
- duplicate chapter title x2: الفهارس
- 285 paragraph(s) shorter than 12 chars — check for fragments
- 1 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: تعريف مرکز
- 20 footnote reference(s) with no body (first: ch-016: ['1'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
