# Group Sorter

Interactive web application for sorting items and fictional characters into custom ranked or categorized groups.

---

## Features

- **Custom Group Management:** Create, rename, and organize items or characters into custom groups.
- **JSON Templates & Persistence:** Load and save group configurations using JSON (`data/sample-template.json`, `groups/sample-template.json`).
- **One-Click Local Launch:** Double-click `start.bat` on Windows or run `server.py` to serve the app locally.

---

## Project Structure

```text
group-sorter/
├── index.html                # Main web interface
├── server.py                 # Local HTTP server
├── start.bat                 # Windows one-click launcher
├── data/
│   └── sample-template.json  # Sample template data
└── groups/
    └── sample-template.json  # Sample group configuration
```

---

## Getting Started

### Windows (One-Click)

Double-click **`start.bat`** to launch the local server and open the application in your browser.

### Command Line

```bash
python server.py
```
