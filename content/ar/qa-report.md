# Source QA — kamal-al-din (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 122 |
| blocks | 3486 |
| source → extracted chars | 1,489,479 → 1,489,615 (0.0% lost) |
| print page markers | 1026 |
| footnote refs / bodies | 2006 / 2006 |

## Blocking (0)

- none

## Warnings (8)

- duplicate chapter title x2: هویة الکتاب
- duplicate chapter title x2: [ردُّ إشكال]:
- duplicate chapter title x4: [اعتراض آخر]:
- duplicate chapter title x2: الفهرس
- duplicate chapter title x2: تعريف مرکز
- 68 paragraph(s) shorter than 12 chars — check for fragments
- 8 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: تعريف مرکز; تعريف مرکز

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
