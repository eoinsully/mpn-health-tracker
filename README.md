mpn-health-tracker
Privacy-first, single-file web app for tracking Myeloproliferative Neoplasms (PV, ET, MF). Log blood counts, iron panels, MPN-10 symptoms, meds, weight, and Amazfit watch data. Stored locally in your browser with optional Supabase cloud sync. Not medical advice.
MPN Health Tracker

A privacy-first, single-file web application for tracking Myeloproliferative Neoplasms (MPNs), including *Polycythemia Vera (PV)*, *Essential Thrombocythemia (ET)*, *Myelofibrosis (MF)*, and *re-MF / MPN-U*.

Built to run directly in a browser with no build step or backend server, it stores data locally in `localStorage` by default and supports optional per-user cloud sync through *Supabase*.

> *Disclaimer:* MPN Health Tracker is a personal tracking tool, not a medical device. It does not provide medical advice, diagnosis, or treatment decisions. Always review blood counts, symptoms, and medication changes with your haematologist or care team.
## Screenshots

*(All screenshots use dummy sample data for "Joe Blogs".)*

### Dashboard
![Dashboard](screenshots/Dashboard.JPG)

### Interactive Body Map
![Interactive Body Map](screenshots/bodymap.JPG)

### Blood Counts (FBC)
![Blood Counts](screenshots/BloodCounts.JPG)

### Symptoms (MPN-10)
![Symptoms MPN-10](screenshots/Symptoms.JPG)

### Iron & Brain
![Iron and Brain](screenshots/Iron&Brain.JPG)

### Amazfit Watch
![Amazfit Watch](screenshots/smartwatch.JPG)

### Profile & Weight
![Profile and Weight](screenshots/Profile&Weight.JPG)

### Nutrition & Meals
![Nutrition and Meals](screenshots/Nutrition&Meals.JPG)

### Supplements & Logs
![Supplements and Logs](screenshots/Supplements&Logs.JPG)

### Independent Panels
![Independent Panels](screenshots/ndependentPanels.JPG)

### CSV Import
![CSV Import](screenshots/CSVImport.JPG)
Features

Dashboard & Charts: Color-coded KPI cards against PV/clinical targets (including Hematocrit `< 45%` / `0.45`), a discrete bar/threshold chart with metric comparisons, functional iron depletion alerts, and latest symptom/watch snapshots.
  Blood Counts (FBC): Log and import Hematocrit (auto-normalized from `%` or `L/L`), Haemoglobin, Platelets, WBC, RBC, MCV, and RDW.
  Independent Panels: Track Ferritin, TSAT%, Vitamin B12, Folate, Vitamin D, Thyroid markers (TSH, FT4, FT3), hormones (Total T, Free T, SHBG), and kidney/metabolic markers (eGFR, Creatinine, Uric Acid).
  Symptoms (MPN-10): Daily 0–10 sliders with live Total Symptom Score (TSS), traffic-light face grids, and historical TSS bar charts.
  Iron & Brain: Visual proxy comparisons of TSAT% marrow demand vs. reserve alongside daily dopamine/serotonin proxy check-ins.
  Interactive Body Map:Switch between *Organs & Labs*, *Iron & Marrow*, and *O₂ & Circulation* views to inspect metrics linked to brain, thyroid, lungs, kidneys, and bone marrow.
  Profile & Weight: Frame-based healthy weight range calculations (no BMI), daily weight/circumference/grip/sit-to-stand logs, trend charts, and observational medication-change notes.
  Amazfit / Watch Import: Log daily metrics (Sleep Score, Sleep Duration, Resting HR, SpO₂, Stress, Steps) or import `.csv` and SQLite `.db` (e.g., Health Connect) files locally via SQL.js.
  Risk Events, Nutrition & Lifestyle: Log migraines/clots/bleeding events, meal/macro drafts (including photo/text/JSON helpers), hydration, supplements, exercise, and MPN medications.
  CSV / JSON Import & Export: FBC CSV templates, Watch CSV templates, full JSON backups, and local reset controls.
  Optional Supabase Cloud Sync:Email/password or magic-link authentication with row-level security to sync across devices.

Quick Start (Local Only)

1. Download `index.html` (or `mpn-health-tracker-v22.html`) from this repository.
2. Double-click it to open in any modern desktop or mobile browser.
3. Start logging entries—everything stays in that browser's `localStorage`.
4. Export a backup periodically via CSV Import / Export → Export Full Backup (JSON).

Optional Cloud Sync (Supabase)

1. Create a free project at [supabase.com](https://supabase.com).
2. In the app, click Local Only in the top-right corner and expand SQL Schema.
3. Run that SQL in your Supabase SQL Editor to create `public.pv_tracker_state` and enable Row Level Security (RLS):

```sql
create table if not exists public.pv_tracker_state (
  user_id uuid primary key references auth.users(id) on delete cascade,
  state_json jsonb not null default '{}'::jsonb,
  updated_at timestamptz not null default now()
);
alter table public.pv_tracker_state enable row level security;
create policy "Users manage own tracker state"
  on public.pv_tracker_state for all
  using (auth.uid() = user_id)
  with check (auth.uid() = user_id);
```

4. Copy your Project URL and Publishable / Anon Key** from Supabase Project Settings → API.
5. Paste them into the app's sync modal, click Save & Connect, sign in, and use Push Local → Cloud or Pull Cloud → Local.

Privacy & Security Notes

* No API keys or personal health records are hardcoded into the HTML file.
* Supabase credentials entered in the modal are stored only in that browser's `localStorage` (`pv_supabase_config_v1`).
* Third-party CDN scripts (Tailwind CSS, Chart.js, SQL.js, and Supabase JS) are loaded at runtime for rendering, local `.db` parsing, and optional sync.
