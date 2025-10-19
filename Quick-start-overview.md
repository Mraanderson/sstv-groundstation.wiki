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

## 3. Menu Options

The launcher provides a comprehensive set of tools for managing the application.

### Main Menu

1.  **Run web app**: Starts the Flask web server, making the groundstation dashboard accessible in your web browser. It also ensures all Python dependencies are installed first.
2.  **Pull latest**: Updates the application to the latest version from GitHub using a detached helper script to prevent file-locking issues.
3.  **Switch branch**: Allows you to switch between different versions (branches) of the application.
4.  **Backup**: Copies your received images and audio recordings to a separate backup directory (`~/sstv-files`).
5.  **Restore**: Restores your backed-up images and recordings from the backup directory.
6.  **Remove repo**: Deletes the entire `~/sstv-groundstation` application directory. **Use with caution!**
7.  **Install essentials**: Installs required system-level software like `git`, `python3`, `sox`, and `rtl-sdr`.
8.  **Run at boot**: Opens the "Boot & Service Options" sub-menu for managing background services.
0.  **Exit**: Closes the launcher.

### Boot & Service Options Menu

This sub-menu (accessed via option `8` from the main menu) allows you to manage services that run automatically.

1.  **Enable web app service**: Creates a `systemd` service to automatically start the main web application on system boot.
2.  **Disable web app service**: Disables and removes the web application's `systemd` service.
3.  **Update code & restart web app**: A shortcut that stops the service, pulls the latest code, and restarts the service.
4.  **Enable TLE updater (12hr)**: Creates a `systemd` timer to automatically download fresh satellite TLE data every 12 hours, ensuring tracking accuracy.
5.  **Disable TLE updater**: Disables and removes the automated TLE updater service.
9.  **Back**: Returns to the Main Menu.

---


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