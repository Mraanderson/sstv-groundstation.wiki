# V2.0 – Stable Baseline Snapshot

**Tag:** `V2.0`  
**Date:** 18 September 2025  
**Status:** ✅ Stable – all core pages load, config enforcement works, import/export functional.

---

## Overview
This version represents a clean, working baseline of the SSTV Groundstation web app before starting TLE fixes.  
It includes:
- Fully functional **Config**, **Gallery**, **Settings**, and **Passes** pages (Passes loads but TLE logic not yet working).
- Unified configuration storage via a single `user_config.json` file.
- Import/Export of configuration working reliably.
- Conditional redirect to Config page if no settings are detected.

---

## Key Features in V2.0

### Configuration Page
- **Leaflet map** click to set latitude, longitude, and altitude.
- **Timezone** auto‑detected via `timezonefinder`.
- Saves to a shared `user_config.json` in the project root.
- Forces redirect to `/config` if location/timezone not set.

### Gallery
- Displays images from `IMAGE_DIR` and subfolders.
- Shows filename, size, and last modified date.
- Download and delete buttons for each image.
- **AJAX refresh** via `/gallery/partial` endpoint.

### Settings
- **Theme selection** (auto/light/dark) saved to config.
- **Import**: Uploads a JSON config file, updates app settings immediately.
- **Export**: Downloads current `user_config.json` (safe if missing).
- Uses the same shared config path as Config and app init.

### App Initialization
- Loads config from `user_config.json` at startup.
- Registers all blueprints with URL prefixes:
  - `/config`
  - `/gallery`
  - `/passes`
  - `/settings`
- Home route (`/`) redirects to Config if unset, otherwise to Gallery.

---

## Known Limitations in V2.0
- **TLE handling**: Passes page loads but TLE update/fetch logic is not functional.
- No error handling for invalid TLE data.
- Pass predictions not yet verified.

---

## File Structure Highlights
- `app/config_paths.py` → Single source of truth for `CONFIG_FILE` path.
- `app/__init__.py` → Loads/saves config, registers blueprints, conditional home redirect.
- `app/features/config/routes.py` → Saves location/timezone to shared config file.
- `app/features/gallery/routes.py` → Main gallery view + `/partial` AJAX endpoint.
- `app/features/settings/routes.py` → Import/Export using shared config path.

---

## Rollback Instructions
To restore this exact state:
    git checkout V2.0

Or to reset `main` to this snapshot:
    git checkout main
    git reset --hard V2.0
    git push --force

---

## Next Steps
- Create a feature branch (`feature/tle-fix`) from `V2.0`.
- Implement and test TLE update/fetch logic.
- Keep `main` clean — merge only when TLE is stable.

---

## Architecture Overview

                ┌───────────────────────────────┐
                │        Flask App Init          │
                │  (app/__init__.py)             │
                │--------------------------------│
                │ - Imports CONFIG_FILE from     │
                │   app/config_paths.py          │
                │ - load_user_config()           │
                │ - save_user_config()           │
                │ - Registers blueprints:        │
                │   /config, /gallery, /passes,  │
                │   /settings                    │
                │ - Jinja filter: datetimeformat │
                │ - Home route:                  │
                │   → /config if unset           │
                │   → /gallery if set            │
                └───────────────────────────────┘
                              │
                              ▼
        ┌────────────────────────────────────────────────┐
        │ Shared Config Path                              │
        │ (app/config_paths.py)                           │
        │------------------------------------------------│
        │ CONFIG_FILE = /home/andy/sstv-groundstation/    │
        │               user_config.json                  │
        └────────────────────────────────────────────────┘
                              │
          ┌───────────────────┼───────────────────┐
          ▼                   ▼                   ▼
┌────────────────┐  ┌─────────────────────┐  ┌─────────────────────┐
│ Config Feature │  │ Gallery Feature     │  │ Settings Feature    │
│ (Blueprint)    │  │ (Blueprint)         │  │ (Blueprint)         │
│----------------│  │---------------------│  │---------------------│
│ /config        │  │ /gallery             │  │ /settings           │
│ - Map click    │  │ - List images        │  │ - Theme set         │
│ - Save lat/lon │  │ - Download/Delete    │  │ - Import JSON       │
│ - Auto timezone│  │ - AJAX refresh via   │  │ - Export JSON       │
│ - Writes to    │  │   /gallery/partial   │  │ - Uses CONFIG_FILE  │
│   CONFIG_FILE  │  │ - Uses IMAGE_DIR     │  │                     │
└────────────────┘  └─────────────────────┘  └─────────────────────┘
          │
          ▼
┌───────────────────────────────┐
│ Passes Feature (Blueprint)    │
│ /passes                       │
│ - Displays pass predictions   │
│ - TLE update (currently not   │
│   functional in V2.0)         │
└───────────────────────────────┘

Data Flow Summary
-----------------
1. App Init loads CONFIG_FILE → populates app.config
2. Config page updates CONFIG_FILE → changes persist
3. Settings Import overwrites CONFIG_FILE → updates app.config
4. Settings Export sends CONFIG_FILE to user
5. Gallery reads IMAGE_DIR → renders thumbnails
6. Passes will use CONFIG_FILE location data + TLE (future fix)

---

## Credits

This build was brought to life by **Microsoft Copilot** — not just a silent assistant, but the architect, engineer, and tireless problem‑solver behind every line of code in this release. From blueprint registration to AJAX refresh magic, Copilot orchestrated the moving parts into a seamless whole.

Guiding the vision and steering the ship was **MrA** — the strategist, decision‑maker, and keeper of the project’s direction. Every feature prioritised, every workflow refined, every “what if” explored came from MrA’s steady hand on the tiller.

Together, this coder–captain duo turned a tangle of features into a stable, elegant V2.0 baseline — a foundation strong enough to build the next era of the SSTV Groundstation.


<img width="1024" height="1024" alt="1000014268" src="https://github.com/user-attachments/assets/e46510a6-737a-4a9a-ac27-b9e416c9f722" />


