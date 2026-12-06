# Group Sorter

An interactive, dark-themed hierarchical web application for organizing, categorizing, searching, and sorting items or fictional characters into nested custom groups, backed by a lightweight local Python server with automatic browser lifecycle management and lossless JSON v2 persistence.

---

## Features

- **Dynamic Multi-Level Hierarchical Grouping:**
  - Define arbitrary attribute keys (e.g., `Series`, `Role`, `Tier`) and reorder grouping priority via drag-and-drop or `▲` / `▼` controls.
  - Toggle any grouping level active/inactive on the fly to dynamically reshape the collapsible tree view.
- **Leaf Sorting & Order Reversal:** Sort leaves within each group by `Creation Date`, `Modification Date`, `Alphabetical`, or any custom attribute key, with ascending/descending toggle.
- **Real-Time Search & Tree Controls:**
  - Instant filtering across item names and attributes (`/` or `Ctrl+F` to focus, `Esc` to clear).
  - One-click **Expand All** / **Collapse All** group toggles and live item count badges.
- **Smart Add/Edit Workflow:**
  - Modal editor (`Edit` / `Delete`) and sidebar quick-add form with `<datalist>` autocomplete populated dynamically from existing attribute values.
- **Schema v2 & Lossless Numeric Formatting:**
  - Preserves exact numeric literal formatting (e.g., `8.0` vs `8`) on import/export via `parseJsonPreservingNumbers` and `JSON.rawJSON`.
  - Automatically migrates legacy v1 flat-object JSON files (`Name`, `_createdAt`, `_modified`) into the normalized v2 schema on import.
- **Auto-Shutting-Down Local Server (`server.py`):**
  - Serves on `http://127.0.0.1:8085` (automatically scanning ports `8085–8104` if occupied).
  - Heartbeat & `pagehide` beacon watchdog automatically shuts down the background Python server `4.5s` after the browser tab closes (with a `1.5s` grace period for page reloads).

---

## JSON Schema (v2)

Datasets stored in `groups/` and `data/` follow this normalized schema:

```json
{
  "version": 2,
  "settings": {
    "sortLeavesBy": "Creation Date",
    "isReverse": false
  },
  "groupConfigs": [
    { "name": "Series", "active": true },
    { "name": "Role", "active": true },
    { "name": "Tier", "active": false }
  ],
  "items": [
    {
      "id": "char_01_lelouch",
      "name": "Lelouch vi Britannia",
      "createdAt": "2024-01-01T00:01:00.000Z",
      "updatedAt": "2024-01-01T00:01:00.000Z",
      "attributes": {
        "Series": "Code Geass",
        "Role": "Strategist",
        "Tier": "S+"
      }
    }
  ]
}
```

---

## Local Server API (`server.py`)

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/groups` | `GET` | Lists all `.json` datasets available in `groups/` |
| `/api/save` | `POST` | Writes formatted JSON dataset directly to `groups/<filename>.json` |
| `/api/heartbeat` | `POST` | Keeps the server watchdog alive while the browser tab is open |
| `/api/shutdown` | `POST` | Schedules clean shutdown after `1.5s` grace window on tab close |

---

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+S` / `Cmd+S` | Save current dataset directly to `groups/` via `/api/save` |
| `/` or `Ctrl+F` | Focus and select the search bar |
| `Esc` | Clear search query and blur search input |

---

## Project Structure

```text
group-sorter/
├── index.html                 # Complete single-page frontend UI, tree engine, and v2 serializer
├── server.py                  # ThreadingHTTPServer with /api/* endpoints and heartbeat watchdog
├── start.bat                  # Windows launcher (starts server.py silently / opens browser)
├── .gitignore                 # Ignores __pycache__/ and personal groups/my-favorite-characters.json
├── data/
│   └── sample-template.json   # Built-in fallback example dataset
└── groups/
    └── sample-template.json   # Saved group configuration template
```

---

## Getting Started

### Option 1: Windows One-Click Launch
Double-click **`start.bat`** to start the server and open the app automatically in your default browser.

### Option 2: Command Line
```bash
python server.py
```

If port `8085` is already running an instance, running `python server.py` opens a new browser tab to the existing instance and exits cleanly.
