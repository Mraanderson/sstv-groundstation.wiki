# 🚀 Quick Start Guide

## 📥 Bootstrap in one line

Run this one‑liner to fetch the launcher script, make it executable, and start it:

```bash
curl -o launcher.sh https://raw.githubusercontent.com/Mraanderson/sstv-groundstation/main/launcher.sh && chmod +x launcher.sh && ./launcher.sh
```

or with `wget`:

```bash
wget https://raw.githubusercontent.com/Mraanderson/sstv-groundstation/main/launcher.sh -O launcher.sh && chmod +x launcher.sh && ./launcher.sh
```

---

## 1. First run
- The launcher will automatically **clone the `main` branch** of the repository into `~/sstv-groundstation`.
- It will set up the Python virtual environment and install requirements.

---

## 2. Subsequent runs
Just run:

```bash
./launcher.sh
```

Then choose **Option 1: Run** from the menu.  
Wait until the web server finishes loading.

---

## 3. Menu options

1. **Run web app**  
   - Activates the Python virtual environment  
   - Installs requirements if needed  
   - Checks for required system binaries (`sox`, `rtl_sdr`)  
   - Launches the Flask server on port `5000`

2. **Pull latest** → update the current branch with `git pull`  
3. **Switch branch** → list and check out a different branch  
4. **Backup** → copy `images/` and `recordings/` into `~/sstv-files/`  
5. **Restore** → restore `images/` and `recordings/` from `~/sstv-files/`  
6. **Remove repo** → delete `~/sstv-groundstation` (⚠️ destructive)  
7. **Exit**

---

## 4. Access the Web Interface
Open your browser and go to the site (e.g. `http://<your-pi-ip>:5000`).

1. **Config** → set your location and save  
2. **Diagnostics** → calibrate the SDR  
3. **TLE Data** → confirm orbital data is populated  
4. **Recordings** → enable recordings to start capturing ISS passes  

---

## 5. Additional features (in progress)
- **Upload WAV file** → decode and store  
- **Image Gallery** → browse decoded images  
- **Upload your own SSTV images** → coming soon