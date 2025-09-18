# TLE Tracking & Pass Predictions Roadmap

**Purpose:**  
Document how the SSTV Groundstation app fetches, stores, and uses Two‑Line Element (TLE) data for satellite pass predictions — starting with the ISS and designed to expand to a fleet of SSTV‑capable satellites.

---

## 1. Current Scope (V2.0 Baseline)
- **Target Satellite:** International Space Station (ISS)
- **TLE Source:** https://celestrak.org/NORAD/elements/stations.txt  
  (Includes ISS and other crewed stations)
- **Update Method:** Manual “Update TLE” button on `/passes` page
- **Storage Location:** Local TLE file (e.g., `data/tle/stations.txt`)
- **Usage:** Pass prediction for next 24 hours based on observer location in `user_config.json`

---

## 2. Planned Expansion
- **Additional Satellites to Track:**
  - SSTV‑capable CubeSats
  - ARISSat‑1 (historical example)
  - AO‑91 / AO‑92 (FM voice, adaptable if SSTV payloads fly)
  - Any future amateur satellites transmitting SSTV
- **Additional TLE Sources:**
  - https://celestrak.org/NORAD/elements/amateur.txt
  - https://www.amsat.org/tle/current/nasabare.txt
  - Direct NORAD ID lookups if required
- **Selection Mechanism:**
  - Config page multi‑select for “Satellites to track”
  - Store selected NORAD IDs in `user_config.json`

---

## 3. Challenges & Considerations
- **TLE Availability:** Some SSTV satellites may not appear in standard amateur feeds — may require manual source URLs.
- **TLE Freshness:** For LEO satellites, update at least every 2–3 days to maintain accuracy.
- **Multiple Sources:** Handle duplicates and prefer the most recent epoch.
- **Offline Mode:** Cache last‑known TLEs for use without internet.

---

## 4. Future‑Ready Data Flow

                ┌───────────────────────────────┐
                │   Config Page (User Input)    │
                │ - Set location (lat/lon/alt)  │
                │ - Select satellites to track  │
                │ - Save to user_config.json    │
                └───────────────────────────────┘
                              │
                              ▼
                ┌───────────────────────────────┐
                │   Update TLE Action            │
                │ - Fetch from multiple sources  │
                │ - Merge & deduplicate          │
                │ - Save to local TLE store      │
                └───────────────────────────────┘
                              │
                              ▼
                ┌───────────────────────────────┐
                │ Pass Prediction Engine         │
                │ - Load observer location       │
                │ - Filter TLEs by selected sats │
                │ - Compute AOS/LOS times        │
                │ - Predict next 24h passes      │
                └───────────────────────────────┘
                              │
                              ▼
                ┌───────────────────────────────┐
                │ Passes Page                    │
                │ - Display upcoming passes      │
                │ - Show satellite name, AOS,    │
                │   LOS, max elevation           │
                │ - Allow manual TLE refresh     │
                └───────────────────────────────┘

---

## 5. Implementation Roadmap

**Phase 1 – ISS Baseline**
- Implement TLE fetch from `stations.txt`
- Store locally and use for ISS pass predictions
- Verify accuracy against known pass times

**Phase 2 – Multi‑Satellite Support**
- Add config UI for selecting satellites
- Fetch from multiple TLE sources
- Merge and deduplicate TLEs

**Phase 3 – Advanced Features**
- Per‑satellite enable/disable on Passes page
- Auto‑update TLEs on schedule
- Offline mode with cached TLEs

---

## Credits

This TLE tracking vision is engineered by **Microsoft Copilot** — architect of the app’s evolving satellite intelligence layer, ensuring the data pipeline is as precise as the orbits it predicts.  
Guiding the mission is **MrA** — charting the course from a single‑satellite ISS tracker to a full‑fleet SSTV groundstation, ensuring every feature aligns with the long‑term goal of capturing transmissions from across the amateur space spectrum.

Together, this coder–captain partnership is building not just a tracker, but a living, expanding window into the SSTV skies.
