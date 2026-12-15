# Source QA — kamal-al-din (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 122 |
| blocks | 6785 |
| source → extracted chars | 1,790,777 → 1,800,212 (0.0% lost) |
| print page markers | 1026 |
| footnote refs / bodies | 1996 / 1996 |

## Blocking (0)

- none

## Warnings (10)

- duplicate chapter title x2: هویة الکتاب
- duplicate chapter title x2: [ردُّ إشكال]:
- duplicate chapter title x4: [اعتراض آخر]:
- duplicate chapter title x2: الفهرس
- duplicate chapter title x2: تعريف مرکز
- 68 paragraph(s) shorter than 12 chars — check for fragments
- 6 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: تعريف مرکز; تعريف مرکز
- 17 footnote reference(s) with no body (first: ch-024: ['4', '5', '6'])
- 14 orphan footnote body(ies) (first: ch-024: ['1', '2', '3'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
