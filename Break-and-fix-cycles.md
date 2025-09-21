# 🤖 AI Break/Fix Cycles

One of the most fascinating parts of this project has been watching how Copilot’s suggestions can both **move the project forward** and occasionally **break the running build** — followed by a collaborative fix.  
These moments aren’t intentional sabotage; they’re the natural result of live, iterative development with an AI partner.

---

## Why This Happens
Break/fix cycles usually come from:
- **Context drift** – Suggestions are based on an earlier version of the code, so new changes don’t quite fit.
- **Ambiguity** – A request leaves room for interpretation, and the chosen approach doesn’t match the existing structure.
- **Integration friction** – Code works in isolation but fails when dropped into the evolving system.
- **Version mismatches** – Using methods from a different library version than the one installed locally.

---

## Examples From This Project

### 1. The `.observe()` Loop
**Request:** “Fix the max elevation calculation.”  
**Copilot suggestion:** Used `observer.at(peak_time).observe(sat)` — which caused  
`AttributeError: 'Geocentric' object has no attribute 'observe'`.  
**Diagnosis:** The method was being called on the wrong object type.  
**Fix:** Switched to vector subtraction:  
```python
alt_deg = (sat - observer).at(peak_time).altaz()[0].degrees
```
**Lesson:** Be explicit about the object types and the Skyfield pattern you want.

---

### 2. HTML Table Overflow
**Request:** “Make the passes table fit without scrolling.”  
**Copilot suggestion:** Removed the frequency column but left wide date/time formatting.  
**Result:** Still spilled on smaller screens.  
**Fix:** Moved `Max Elev (°)` into the second column and kept only essential columns.  
**Lesson:** UI changes need both **structural** and **content** adjustments.

---

### 3. Branch Merge Confusion
**Request:** “Are all branches now the same?”  
**Copilot suggestion:** Checked local merge logic — but merges had been done on GitHub.  
**Result:** Advice didn’t match the actual workflow.  
**Fix:** Clarified that the merges were remote, explained how to check branch status on GitHub, and confirmed which branches were in sync.  
**Lesson:** Always state where the action is happening — local or remote — when asking for Git help.

---

## Why This Is Valuable
These cycles:
- Force clearer, more specific requests.
- Surface hidden assumptions in the codebase.
- Build troubleshooting skills in both AI and human.
- Document the *real* path a project takes — not just the “happy path.”

---

## How to Minimise Break/Fix Loops
- **Be specific** – Include object types, library versions, and desired patterns in your request.
- **Stay focused** – Work on one change at a time to avoid cross‑feature conflicts.
- **Test early** – Run code after each small change to catch issues quickly.
- **Document fixes** – Keep a record of what broke and how it was resolved (like this page).

---

📌 *This page will grow as the project continues — each new break/fix is another data point in understanding how AI‑assisted development really works in practice.*
