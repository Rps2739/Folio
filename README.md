# Folio: merge and convert files to PDF, without uploading them anywhere

Select files in Windows Explorer, right-click, choose **Merge to PDF** and you're done. Folio is a free, offline alternative to sites like iLovePDF. Your files never leave your computer.

> **Demo video:** _add link here_

---

## The problem

Students and professionals merge PDFs constantly: assignment submissions, application documents, scanned IDs, bills for reimbursement. The usual tools have three problems:

- **Privacy:** online tools need you to upload ID proofs, transcripts and offer letters to a third-party server.
- **Friction:** open a browser, upload, wait, reorder, download, rename, every single time.
- **Mixed files:** the documents are rarely all PDFs. A Word file, two phone photos (including iPhone HEIC) and a scanned PDF need converting before you can merge.

## Who it's for

Anyone who regularly bundles documents, and especially anyone handling **personal or confidential files**.

## What it does

- **Right-click → Merge to PDF** on any selection of files, with all of them opening in one window
- **Mix any file types:** PDF, images (JPG, PNG, HEIC, WebP and more), text files and Office files (Word, Excel, PowerPoint, through LibreOffice)
- **Visual ordering:** a card with a first-page preview for each file; drag to reorder, rotate, preview and undo removals
- **Right-click → Convert to PDF** for Word, PowerPoint and Excel files, saved next to the original
- **Safe by design:** originals are never changed, existing files are never overwritten (`_2`, `_3` …), and bad files (password-protected or corrupt) are flagged and skipped with a clear reason
- Keyboard shortcuts, light and dark themes, bookmarks and page numbers

## Key product decisions

| Decision | Why |
|---|---|
| **Offline, no account, no telemetry** | Privacy is the core reason to use it. No network calls at all while it runs. |
| **Lives in the right-click menu** | It shows up where the files already are; no app to open first |
| **Never modify or overwrite** | A tool you use without thinking must never destroy anything |
| **Skip bad files instead of failing** | One locked PDF shouldn't block a 20-file merge; the reason is shown on the file's card |
| **Free, open-source parts only** | No trials, paid tiers or licence worries in the components it is built on |

## Quality

- **301 automated tests**, including a randomised stress test over 13 different seeds
- **150-file stress test:** files added in 66 ms, previews ready in 1.5 s, merged in 0.7 s
- Checked through the real Windows right-click flow, including folder names with spaces and Hindi characters

## Docs

| Document | What's in it |
|---|---|
| [`product/PRD.md`](product/PRD.md) | Problem, users, goals and metrics, requirements, roadmap |
| [`product/ARCHITECTURE.md`](product/ARCHITECTURE.md) | How it works, design decisions, safety rules |

## Tech stack

Python 3.11 · customtkinter · pypdf · img2pdf · Pillow and pillow-heif · reportlab · LibreOffice (headless, for Office files) · pytest

## About this repository

This repository is a project showcase. The source code is private and is not published here. No licence is granted to use, copy, modify or distribute any part of this project. © Pranav. All rights reserved.

A live walkthrough or demo is available on request.
