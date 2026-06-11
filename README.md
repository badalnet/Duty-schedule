# Duty Schedule — Operator Notes

This is the human-readable spec for the duty-roster pipeline in `D:\Puko\`.
The code lives in:

| File                     | Role                                                  |
|--------------------------|-------------------------------------------------------|
| `generate_month.py`      | Builds a full month of roster + leave rows into `duty.db` |
| `refresh_duty.py`        | Every-minute task that marks the active shift on each engineer |
| `duty_automation.py`     | Per-day run that syncs the schedule table from a planner source |
| `duty_app.py`            | Flask API + dashboard (`duty-dashboard.html`)         |
| `schedule_refresh.xml`   | Windows Task Scheduler definition (runs `refresh_duty.py` every minute) |
| `init_db.py`             | One-shot SQLite schema bootstrap                      |
| `apply_leave.py` *(external)* | Manual leave entry; re-run `generate_month.py --wipe` to apply |
| `verify_roster.py`       | Invariant checks after generation                     |

---

## 1. Tiers

The roster has two tiers of people:

| Tier         | Count | Members                                      | Pattern |
|--------------|-------|----------------------------------------------|---------|
| **Manager**  | 9     | All manager-grade employees                  | Sun-Thu M, Fri+Sat DO |
| **Support**  | 8     | Sr. Support Engineers, ids 3,4,8,9,10,11,12,13 | Rotating (see Rule 2/3) |
| → Pinned     | 1     | Moumita (id 8) — follows manager pattern     | Sun-Thu M, Fri+Sat DO |
| → Rotating   | 7     | ids 3,4,9,10,11,12,13                         | Per-week rotation |

All weekdays are working days. Friday and Saturday are NOT company
holidays — they're just days off for whoever is on the DO rotation.

---

## 2. Three mandatory rules for Support rotation

### Rule 1 — DO cap

Total DO days per engineer in a month is ≤ 9. Managers are always 9.
Support target is 9; soft cap with fairness balancing, overflow only if
the math forces it.

### Rule 2 — 2-day DO block (Fri + Sat)

Each calendar week, **2 of the 7 rotating engineers** are designated the
**"weekend DO pair"**. They DO both Friday and Saturday — a 2-day DO
block that fits the natural weekend and counts as the weekly block. The
pair rotates across weeks for fairness.

```
Week N:    [Engineer A, Engineer B]  ← weekend DO pair
Week N+1:  [Engineer C, Engineer D]
Week N+2:  [Engineer E, Engineer F]
...
```

### Rule 3 — Stable per-week shift code

For the 5 non-weekend-DO rotating engineers, each engineer's **Sun-Thu
shift code** is fixed for the whole week. It is one of:

```
M   (morning,   09:00 – 18:00)
M   (morning,   09:00 – 18:00)
EE  (early eve, 11:00 – 20:00)
E   (evening,   14:00 – 22:00)
E   (evening,   14:00 – 22:00)
```

The two weekend-DO engineers work M on Sun-Thu. Their DO block starts
on Friday.

---

## 3. Daily Sun-Thu template

Each Sun-Thu day, of the (Moumita + 7 rotating = 8 engineers):

- **3 M**, **1 EE**, **2 E** are working
- **2 of the 5 non-weekend-DO rotating** engineers are DO
- The 2 weekend-DO engineers work M that day

The 2 daily DOs are picked by a **greedy fairness algorithm**:

1. Drop the previous day's DOs
2. Drop anyone in role `EE` (only one EE per day, can't be DO)
3. Sort remaining by `(DO count this month, id)`
4. Take the first 2
5. If pool is empty, relax the EE rule, then the prev-day rule

The weekend-DO pair is *not* affected — they are always M.

---

## 4. Friday template

1. **Weekend-DO pair** is DO (2 people)
2. **+ 2 more DO** from the 5 non-pair rotating, chosen by fairness
3. **Thursday DOs MUST work** — this breaks any run before the Fri+Sat block
4. The remaining engineers split: 1 EE + 1 M + 1 E (rest M)

---

## 5. Saturday template

1. **Weekend-DO pair** is DO (2 people)
2. **+ 1 more DO** from the 5 non-pair rotating
3. **Friday DOs SHOULD work** — prevents a 3-day block across the week
4. Saturday-DOs (the weekend pair) are NOT Sunday-DO (no cross-week blocks)

---

## 6. Leave workflow

Leaves are **never** auto-generated.

```
1. Engineer asks for leave
2. insert into `leaves` (apply_leave.py or direct SQL)
3. python generate_month.py 2026-07 --wipe
4. Roster rebuilds with leave applied
5. To restore: delete the leave row + re-run --wipe
```

---

## 7. Shift windows (live "who's on duty right now?")

| Code | Window          | Used by        |
|------|------------------|----------------|
| M    | 09:00 – 17:59   | Morning        |
| EE   | 11:00 – 19:59   | Early evening  |
| E    | 14:00 – 21:59   | Evening        |
| LE   | 16:00 – 23:59   | Late evening   |

If "now" falls outside all windows, **no one is marked on_duty** — this is
intentional; the dashboard shows blank rather than wrong.

Priority when windows overlap: **the most specific / latest-starting
window wins**. So at 14:30, the engineer is E (not M and not EE).

---

## 8. Windows Task Scheduler

The `refresh_duty.py` script is registered as a scheduled task:

- **Trigger:** every 1 minute, from 2026-06-08 onwards, no end date
- **Action:** activate venv + `python d:\Puko\refresh_duty.py`
- **Working dir:** `d:\Puko`
- **Multiple instances:** IgnoreNew (don't pile up if a run is slow)
- **On battery:** allowed to start and stop

The task is defined in `schedule_refresh.xml` and installed via
`install_scheduler.ps1` (run as administrator).

---

## 9. Regenerating a month

```powershell
& d:\Puko\.venv\Scripts\Activate.ps1
cd d:\Puko

# Generate next month from today
python generate_month.py

# Specific month
python generate_month.py 2026-07

# Rebuild (wipe existing rows first)
python generate_month.py 2026-07 --wipe
```

After regeneration, **always run** `verify_roster.py` to check the
invariants:

```powershell
python verify_roster.py
```

It checks:

- Total DO per engineer ≤ 9 (support) / = 9 (manager)
- Weekend-DO pair is consistent across Fri+Sat of the same week
- No engineer is DO on 3 consecutive days
- The 2-day block is always Fri+Sat (no mid-week blocks)
- 3M + 1EE + 2E working per Sun-Thu day

---

## 10. Quick reference

```
Tier counts:    9 manager + 1 pinned + 7 rotating = 17 people
DO cap:         9 per engineer per month
Daily DOs:      2 (Sun-Thu), 4 (Fri), 3 (Sat)
Shift code:     M | EE | E | LE
Friday rule:    Thu-DOs MUST work
Saturday rule:  Fri-DOs SHOULD work
Cross-week:     Sat-DO ≠ Sun-DO
Leaves:         manual insert, then --wipe
Live state:     refresh_duty.py every 1 minute
```

---

## 11. Failure modes

| Symptom | Likely cause | Fix |
|---|---|---|
| Dashboard blank for everyone | It's outside all 4 shift windows (00:00 – 09:00) | Expected behaviour, not a bug |
| Dashboard shows wrong person on duty | Task Scheduler stopped; last `refresh_duty.py` run was >1 min ago | Re-install with `install_scheduler.ps1` |
| 10+ DOs for one engineer | `--wipe` was not used after a leave change | Re-run `python generate_month.py 2026-07 --wipe` |
| Two engineers both DO on Sun-Thu on the same day | Engineer's role is EE (EE has only 1 slot); pool too small | Check `verify_roster.py` output; manually adjust pool if math is unsatisfiable |
| Weekend pair rotates same engineer twice in 3 weeks | Rotation algorithm fairness heuristic | Acceptable; fairness is best-effort, not strict round-robin |
