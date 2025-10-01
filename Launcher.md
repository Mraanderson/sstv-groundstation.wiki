# 📡 SSTV Groundstation Launcher

This Bash script simplifies setup, updates, backups, and running the [sstv-groundstation](https://github.com/Mraanderson/sstv-groundstation) project. It supports interactive menus and command-line flags for quick access.

---

## 🚀 Features

- Install or reclone any branch from GitHub
- Switch branches interactively
- Pull latest updates
- Backup and restore `images` and `recordings`
- Run the Flask server locally
- Python virtual environment setup

---

## 📁 Directory Structure

```text
~/sstv-groundstation     # Main application directory
~/sstv-files             # Backup folder for images and recordings
```

---

## 🧪 Requirements

- Bash shell
- Python 3
- Git
- Flask (installed via `requirements.txt`)

---

## 🧰 Usage

### Run the launcher interactively

```bash
./launcher.sh
```

### Command-line options

```bash
-r            Run the Flask server
-u            Pull latest updates
-b            Switch branch
--backup      Backup images and recordings
--restore     Restore from backup
--reclone     Reclone and choose branch
-p <port>     Set custom port (default: 5000)
-e <env>      Set Flask environment (default: development)
-h, --help    Show help
```

---

## 🧭 Menu Overview

### Main Menu

```text
1) Install main branch
2) Advanced install (choose branch)
3) Exit
```

### Admin Menu

```text
1) Pull latest
2) Switch branch
3) Backup (images + recordings)
4) Restore (from backup)
5) Clear & Reclone (choose branch)
6) Back
```

---

## 🗂️ Backup & Restore

### Backup

```bash
./launcher.sh --backup
```

Copies `images` and `recordings` to `~/sstv-files`.

### Restore

```bash
./launcher.sh --restore
```

Restores from `~/sstv-files` into the app directory.

---

## 🧪 Virtual Environment Setup

Automatically handled by the launcher:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

---

## 🟢 Status Check

Displays install status and current branch:

```bash
Installed: yes | Branch: main
```

---

## 📌 Notes

- All operations are color-coded for clarity.
- Uses `set -euo pipefail` for robust error handling.
- Interactive branch selection via `select`.
- Automatically backs up old installs before recloning.

---
