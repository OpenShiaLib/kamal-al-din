# Source QA — kamal-al-din (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 118 |
| blocks | 7303 |
| source → extracted chars | 1,799,939 → 1,800,264 (-0.018% lost) |
| print page markers | 1026 |
| footnote refs / bodies | 2006 / 2006 |

## Blocking (0)

- none

## Warnings (9)

- duplicate chapter title x2: هویة الکتاب
- duplicate chapter title x8: اشارة
- duplicate chapter title x2: [ردُّ إشكال]:
- duplicate chapter title x3: [اعتراض آخر]:
- duplicate chapter title x2: الفهرس
- duplicate chapter title x2: تعريف مرکز
- 82 paragraph(s) shorter than 12 chars — check for fragments
- 2 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: تعريف مرکز; تعريف مرکز

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
