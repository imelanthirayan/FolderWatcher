# FolderWatcher

> A lightweight, production-ready Python plugin that watches one or more folders for real-time filesystem changes built for **RAG pipelines**, document ingestion systems, and any workflow that needs to react when files are added, modified, or deleted.

---

## Why This Exists

### The RAG Synchronisation Problem

In **Retrieval-Augmented Generation (RAG)** systems, your vector store is only as fresh as your source documents. Every time a file is added, updated, or deleted on disk, your embeddings go stale:

```
User edits report.pdf
        │
        ▼
  Vector store still has    ←── Problem: LLM retrieves
  old chunks from report.pdf     outdated context
```

Manually re-indexing on a schedule wastes compute and introduces lag. What you actually need is **event-driven re-indexing** — trigger the pipeline only when something really changed:

```
User edits report.pdf
        │
        ▼
  FolderWatcher detects change
        │
        ▼
  Your callback: re-embed only report.pdf  ←── Fast, cheap, accurate
        │
        ▼
  Vector store updated                     ←── LLM retrieves fresh context
```

FolderWatcher was built exactly for this: reliable, low-noise, event-driven file detection with macOS/Linux production support.

---

## Features

| Feature | Detail |
|---|---|
| **Multi-path watching** | Watch one folder or a list of folders with a single instance |
| **Recursive or flat** | Optionally descend into subdirectories |
| **Extension filtering** | Only react to `.pdf`, `.md`, `.txt`, etc. |
| **Debouncing** | Collapses rapid OS event bursts into one clean callback |
| **Deduplication** | Fingerprints events by `(path, mtime, event_type)` — no double-fires |
| **Filesystem-state verification** | Validates existence at event time — immune to macOS atomic-save noise |
| **File stability check** | Waits for writes to finish before reporting |
| **Folder deletion awareness** | Suppresses per-file noise when a whole directory is deleted |
| **OS noise filtering** | Ignores `.DS_Store`, `~$`, `.sb-*`, `.swp`, resource forks, and more |
| **Three return modes** | `"files"`, `"folder"`, or `"message"` |
| **Graceful shutdown** | Ctrl+C safe; context-manager and `run_forever()` support |
| **Low CPU** | Timer + observer threads only; main loop sleeps |

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         Your Application                            │
│                                                                     │
│   FolderWatcher(["/docs", "/data"], callback=on_change, ...)        │
└────────────────────────────┬────────────────────────────────────────┘
                             │  .start()
                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│               watchdog Observer  (background thread)                │
│                                                                     │
│   /docs  ──┐                                                        │
│            ├──► _DebouncedHandler                                   │
│   /data  ──┘                                                        │
└────────────────────────────┬────────────────────────────────────────┘
                             │  raw OS events (FSEvents / inotify)
                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       _DebouncedHandler                             │
│                                                                     │
│   on_created / on_modified / on_deleted / on_moved                  │
│          │                                                          │
│          ▼                                                          │
│   ① Ignore?  .DS_Store · .swp · ~$ · .sb-* · …     ──► drop       │
│          │                                                          │
│   ② Inside a deleted directory?                     ──► drop       │
│          │                                                          │
│   ③ Extension allowed?                              ──► drop       │
│          │                                                          │
│   ④ Verify filesystem state at event time                          │
│       created / modified: path does not exist       ──► drop       │
│       deleted:            path still exists         ──► drop       │
│          │                                                          │
│   ⑤ Duplicate? (path + mtime_ns + event_type)       ──► drop      │
│          │                                                          │
│   ⑥ File stable? (size unchanged across two polls)  ──► drop      │
│          │                                                          │
│   ⑦ Add to pending  { path → highest-priority event_type }        │
│          │                                                          │
│   ⑧ Reset debounce timer  ◄── resets on every new event           │
│                                                                     │
│          │  (quiet for `debounce` seconds)                          │
│          ▼                                                          │
│   ⑨ _fire()                                                        │
│       • Re-verify: deleted path exists now? → reclassify modified  │
│       • Format payload by return_mode                               │
│       • callback(payload)                                           │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Installation

```bash
pip install -r requirements.txt   # dependency only
pip install .                     # installs package + CLI command
```

---

## Quick Start

Copy `quickstart.py` into your project — it's the minimal integration pattern:

```python
import sys
from pathlib import Path
from FolderWatcher import FolderWatcher


def my_function(changed: list[tuple[str, Path]]) -> None:
    """Replace this with your own logic."""
    for event_type, path in changed:
        print(f"{event_type}: {path}")


folder = sys.argv[1] if len(sys.argv) > 1 else "."

FolderWatcher(path=folder, callback=my_function, return_mode="files").run_forever()
```

Run it:
```bash
python3 quickstart.py /path/to/watch
```

Output example:
```
modified: /path/to/watch/report.pdf
created:  /path/to/watch/notes.txt
deleted:  /path/to/watch/old.md
```

---

## RAG Pipeline Example

```python
from pathlib import Path
from FolderWatcher import FolderWatcher

def on_docs_changed(changed: list[tuple[str, Path]]) -> None:
    for event_type, path in changed:
        if event_type in ("created", "modified"):
            print(f"Re-embedding: {path}")
            # your_vector_store.upsert(path)
        elif event_type == "deleted":
            print(f"Removing from index: {path}")
            # your_vector_store.delete(path)

FolderWatcher(
    path=["/data/documents", "/data/reports"],  # watch multiple folders
    callback=on_docs_changed,
    recursive=True,
    extensions=[".pdf", ".md", ".txt", ".docx"],
    debounce=1.0,
    return_mode="files",
).run_forever()
```

---

## Run in the Background (macOS)

**Quick — current session:**
```bash
nohup python3 quickstart.py /your/folder > watcher.log 2>&1 &
echo $!   # save this PID to stop later
```

**Always-on — starts at login (launchd):**
```bash
cat > ~/Library/LaunchAgents/com.folderwatcher.plist << EOF
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0"><dict>
  <key>Label</key><string>com.folderwatcher</string>
  <key>ProgramArguments</key><array>
    <string>/usr/bin/python3</string>
    <string>/path/to/quickstart.py</string>
    <string>/your/folder</string>
  </array>
  <key>RunAtLoad</key><true/>
  <key>KeepAlive</key><true/>
  <key>StandardOutPath</key><string>/tmp/folderwatcher.log</string>
  <key>StandardErrorPath</key><string>/tmp/folderwatcher.log</string>
</dict></plist>
EOF

launchctl load ~/Library/LaunchAgents/com.folderwatcher.plist
```

---

## Other Usage Patterns

```python
# Context manager — auto-stops after the block
with FolderWatcher("/path/to/watch", callback=on_change):
    time.sleep(60)

# Manual start / stop
watcher = FolderWatcher("/path/to/watch", callback=on_change)
watcher.start()
# ... run your app ...
watcher.stop()

# One-liner convenience function
from FolderWatcher import watch
watch("/path/to/watch", lambda msg: print(msg), return_mode="message")
```

---

## CLI Command

After `pip install .`:
```bash
folder-watcher /path/to/watch
folder-watcher /path/to/watch message
folder-watcher /path/to/watch files 0.5   # 0.5s debounce
```

---

## API Reference

### `FolderWatcher(path, callback, *, recursive, extensions, debounce, return_mode)`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `path` | `str \| Path \| list[str \| Path]` | required | One or more directories to watch |
| `callback` | `Callable` | required | Called on change; receives payload based on `return_mode` |
| `recursive` | `bool` | `True` | Watch subdirectories |
| `extensions` | `list[str] \| None` | `None` | Filter by extension, e.g. `[".pdf", ".md"]`. `None` = all |
| `debounce` | `float` | `1.0` | Seconds of quiet after last event before callback fires |
| `return_mode` | `str` | `"files"` | Shape of the callback payload |

#### Return modes

| Mode | Callback receives | Example |
|---|---|---|
| `"files"` | `list[tuple[str, Path]]` | `[("modified", Path("/docs/a.pdf")), ("deleted", Path("/docs/b.txt"))]` |
| `"folder"` | `Path` or `list[Path]` | `Path("/data/documents")` |
| `"message"` | `str` | `"Folder updated: /docs — 1 created, 2 modified"` |

#### Event types

| Value | Meaning |
|---|---|
| `"created"` | New file appeared |
| `"modified"` | File content changed |
| `"deleted"` | File was permanently removed |
| `"moved"` | File was renamed or moved |

#### Methods

```python
watcher.start()        # start background observer (non-blocking)
watcher.stop()         # stop and join
watcher.run_forever()  # start + block until Ctrl+C
```

---

## Noise Filtering

Silently ignored regardless of extension filters:

| Pattern | Example | Reason |
|---|---|---|
| `.DS_Store` | `.DS_Store` | macOS Finder metadata |
| `._*` prefix | `._myfile.txt` | macOS resource forks |
| `.sb-*` suffix | `file.rtf.sb-ca0e059b-dfz` | macOS safe-save temp |
| `~$` prefix | `~$document.docx` | MS Office temp |
| `.~lock.` prefix | `.~lock.file.odt#` | LibreOffice lock |
| `*.tmp` / `*.swp` / `*~` | `file.tmp` | Editor temp / backup |
| `Thumbs.db` / `desktop.ini` | — | Windows system files |

---

## Project Structure

```
FolderWatcher/
├── FolderWatcher.py   # self-contained plugin — copy or import this
├── quickstart.py       # minimal integration example
├── requirements.txt    # watchdog>=4.0.0
├── pyproject.toml      # package metadata + CLI entry point
├── llms.txt            # AI-readable project summary
└── README.md
```

---

## Requirements

- Python **3.10+**
- [`watchdog`](https://pypi.org/project/watchdog/) ≥ 4.0.0
- macOS or Linux

---

## License

MIT
