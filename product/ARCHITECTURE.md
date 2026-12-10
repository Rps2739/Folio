# Folio: Architecture and decisions

## How a right-click merge works

```
Explorer selection ──► one process per selected file (Windows behaviour)
        │                 │
        │                 └─► the first process becomes the window; the others hand over their paths through a local named pipe
        ▼
  Folio window: cards, ordering, settings
        │
        ▼
  Convert each file to PDF ──► merge (pypdf) ──► save next to the files (never overwriting)
     ├─ PDF: used as-is
     ├─ Images: Pillow / pillow-heif → img2pdf
     ├─ Text: reportlab
     └─ Office: one LibreOffice batch call
```

## Package layout

| Module | Role |
|---|---|
| `mergeapp/` | Conversion engine, merge, command line, single-window handover |
| `mergeapp/ui/` | customtkinter window, cards, convert window, app icon |
| `scripts/` | Add and remove the per-user right-click entries and shortcuts |
| `tests/` | 301 tests, including the randomised stress test |

## Design decisions

| Decision | Why |
|---|---|
| A native window (tkinter), not a local web server | No server and no open port, so less to secure; the right-click flow needs a native window anyway |
| A named pipe to gather multi-select files | Stays on the machine, needs no port, never triggers a firewall prompt; messages are plain JSON |
| A project-local temp folder | The Microsoft Store build of Python can redirect system temp writes where LibreOffice can't see them |
| Office files copied to numbered names before one LibreOffice batch call | Faster than one call per file, and avoids name clashes (`report.docx` and `report.xlsx`) |
| Launch Python in isolated mode (`-I`) | Stops a stray `.py` file in the right-clicked folder from running |
| Registry entries written by PowerShell and `reg import` | The Store build of Python virtualises registry writes |

## Safety rules (enforced by tests)

1. Input files are never modified or deleted.
2. Output never overwrites an existing file.
3. The app writes only the merged PDF, its own temp folder and its own logs.
4. No network calls while it runs.
