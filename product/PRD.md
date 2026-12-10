# Folio: Product Requirements Document

| | |
|---|---|
| **Product** | Folio, an offline tool to merge and convert files to PDF on Windows |
| **Status** | v1 and UI v2 built and tested (301 automated tests); Convert to PDF added |
| **Primary users** | Students and professionals who bundle personal or confidential documents |

---

## 1. Problem

Merging mixed documents into one PDF is a weekly chore (applications, submissions, reimbursements). Online tools mean uploading sensitive files and repeating a slow browser routine. Desktop alternatives are often paid, ad-heavy or PDF-only.

## 2. Users and jobs to be done

| When I… | I want to… | So that… |
|---|---|---|
| submit an application with ID, transcript and certificates | merge them into one PDF without uploading them anywhere | my personal documents stay private |
| have a Word file, phone photos and a PDF | merge them in one step | I don't convert each file first |
| need a PDF of a Word or PowerPoint file | right-click and convert | I don't open Office just to export |
| merge in a hurry | trust that nothing gets overwritten or lost | I don't have to double-check |

## 3. Goals and success metrics

| Goal | Metric | Result or target |
|---|---|---|
| Privacy | Network calls while running | **0** |
| Speed | Time from right-click to merged PDF for a typical bundle | Seconds; 150 files merged in 0.7 s |
| Reliability | Original files changed or overwritten | **Never** (covered by tests) |
| Resilience | A merge failing because of one bad file | Never; bad files are skipped with a reason |
| Quality | Automated tests | 301 passing |

## 4. Requirements

| ID | Requirement | Priority |
|---|---|---|
| F1 | Accept PDF, image, text and Office files in any mix | P0 |
| F2 | Merge in the user's chosen order into one PDF | P0 |
| F3 | Right-click "Merge to PDF" on any multi-file selection, opening one window | P0 |
| F4 | Never modify inputs or overwrite outputs (add `_2`, `_3` …) | P0 |
| F5 | Flag and skip password-protected, corrupt, empty or unsupported files, with the exact reason | P0 |
| F6 | Cards with previews: drag to reorder, rotate, preview, undo remove | P1 |
| F7 | Save location shown clearly and changeable; default is the first file's folder | P1 |
| F8 | Right-click "Convert to PDF" for Office files | P1 |
| F9 | Bookmarks, page numbers, image page-size options | P2 |
| F10 | Keyboard shortcuts, light and dark themes | P2 |

**Hard constraints:** free; offline; open-source dependencies only; no admin rights; changes only one per-user registry key, which the user's own scripts add and remove.


## 5. Out of scope (v1)

Split, compress, page-level reordering, OCR, unlocking PDFs, macOS and Linux.

## 6. Risks

| Risk | Mitigation |
|---|---|
| Office conversion needs LibreOffice (a separate install) | Clear "Needs LibreOffice" message; everything else works without it |
| The first Office conversion is slow (~40 s profile setup) | One-time; later conversions take a few seconds |
| Windows 11 hides classic right-click entries under "Show more options" | Documented; Shift+right-click shows the classic menu directly |

## 7. Roadmap

1. Packaged `.exe` installer on GitHub Releases
2. Split and compress (the most-requested tools after merge)
3. A native Windows 11 top-level right-click entry
