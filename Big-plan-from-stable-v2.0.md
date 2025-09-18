# SSTV Groundstation 2.0 Roadmap

This page outlines the planned development path for SSTV Groundstation 2.0.  
The goal is to integrate features in a logical order, test at each stage, and minimise the risk of breaking existing functionality.

---

## 📅 Visual Roadmap

```mermaid
graph TD
    A[Phase 1: Core Stability & Foundations] --> B[Phase 2: Data Input & Signal Sources]
    B --> C[Phase 3: Decoding & Processing]
    C --> D[Phase 4: UI Enhancements]
    D --> E[Phase 5: Automation & Remote Access]
    E --> F[Phase 6: Advanced Features]

    A -->|Includes| A1(Modular Blueprints)
    A -->|Includes| A2(Error Handling Framework)
    A -->|Includes| A3(Config Management)
    A -->|Includes| A4(TLE Handling)
    A -->|Includes| A5(Pass Prediction)

    B -->|Includes| B1(Local Radio Integration)
    B -->|Includes| B2(WebSDR CLI Integration)
    B -->|Includes| B3(Test Harness Mode)

    C -->|Includes| C1(Multi-Mode SSTV Decoding)
    C -->|Includes| C2(Auto-Mode Detection)
    C -->|Includes| C3(Image Post-Processing)
    C -->|Includes| C4(Metadata Embedding)

    D -->|Includes| D1(Live Pass Map)
    D -->|Includes| D2(Pass Alerts)
    D -->|Includes| D3(Gallery Filters)
    D -->|Includes| D4(Config UI)

    E -->|Includes| E1(Scheduled TLE Updates)
    E -->|Includes| E2(Auto-Start on Boot)
    E -->|Includes| E3(Remote Access)
    E -->|Includes| E4(Data Export)

    F -->|Includes| F1(Multi-Satellite Tracking)
    F -->|Includes| F2(Multi-Receiver Support)
    F -->|Includes| F3(AI Image Tagging)
    F -->|Includes| F4(Community Sharing)
```

---

## 🗺 Phase Breakdown

### **Phase 1 — Core Stability & Foundations**
Goal: Lock in a rock-solid base so later features don’t cause regressions.
- Modular Blueprints
- Error Handling Framework
- Config Management
- TLE Handling
- Pass Prediction

---

### **Phase 2 — Data Input & Signal Sources**
Goal: Make the app flexible in where it gets its SSTV audio/data.
- Local Radio Integration
- **WebSDR CLI Integration** — Identify a WebSDR that allows CLI or API access and feed audio directly into the decoder.
- Test Harness Mode — Feed in pre-recorded SSTV audio files for offline testing.

---

### **Phase 3 — Decoding & Processing**
Goal: Make decoding robust and flexible.
- Multi-Mode SSTV Decoding
- Auto-Mode Detection
- Image Post-Processing
- Metadata Embedding

---

### **Phase 4 — UI Enhancements**
Goal: Improve usability and situational awareness.
- Live Pass Map
- Pass Alerts
- Gallery Filters
- Config UI

---

### **Phase 5 — Automation & Remote Access**
Goal: Make it hands-off and accessible anywhere.
- Scheduled TLE Updates
- Auto-Start on Boot
- Remote Access
- Data Export

---

### **Phase 6 — Advanced Features**
Goal: Expand beyond SSTV basics.
- Multi-Satellite Tracking
- Multi-Receiver Support
- AI Image Tagging
- Community Sharing

---

## 🔗 Where the WebSDR Fits
The **WebSDR-from-CLI** feature is best slotted into **Phase 2**, after the core app is stable but before advanced decoding features.  
This ensures:
- The WebSDR feed can be tested with the same decoder pipeline as local audio.
- If the WebSDR source fails, the app can gracefully fall back to local or test mode.
- Decoding logic only needs to be built once.

---

## 🙌 Credits
- **Mraanderson** — Project vision, direction, and testing, learning everything from scratch along the way.  
- **Microsoft Copilot** — Patiently guiding the build, explaining concepts, writing code, troubleshooting, and structuring the project for maintainability.

---
