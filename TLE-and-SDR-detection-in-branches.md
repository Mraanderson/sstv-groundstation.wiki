## 📡 SSTV Groundstation – Project Progress

This project is building an SDR‑based satellite groundstation for receiving and logging SSTV transmissions from the ISS and other satellites.  
We’re tracking progress in clear stages so contributors and testers can see what’s done, what’s in progress, and what’s coming next.

---

### **Development Roadmap**

| Stage              | Status   | Description |
|--------------------|----------|-------------|
| Show passes        | ✅ Done  | Display upcoming satellite passes in the web UI using Skyfield. |
| Detect SDR         | ✅ Done  | Auto‑detect RTL‑SDR presence and flag in UI. |
| Past passes table  | ⏳ Planned | Display historical passes from `pass_log.csv` in the UI. |
| Log quality data   | ⏳ Planned | Record signal quality metrics during passes for antenna/SDR performance analysis. |

---

### **Visual Timeline**

![SSTV Groundstation Development Timeline](https://copilot.microsoft.com/th/id/BCO.e9be6b3e-7807-44e4-94be-b6346a6ad05d.png)

---

### **Next Steps**
- Implement **Past Passes** table in the UI.
- Add **signal quality logging** from SDR output.
- Consider **automatic TLE refresh** on a schedule.
- Expand to **multi‑satellite tracking** once ISS workflow is stable.
