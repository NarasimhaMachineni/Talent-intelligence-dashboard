# Talent Intelligence Executive Command Center (`Ri8Fit`) — Complete Documentation

> This documentation is verified against `index.html`, `app.js`, `styles.css`, `data.js`, `build_standalone.js`, `server.js`, and `.github/workflows/deploy.yml`.

---

## 1. Executive Overview & Live Deployment

The **Talent Intelligence Executive Command Center (`Ri8Fit`)** is a client-side single-page application (SPA) built for **Clinical Data Management (CDM)** recruitment tracking, pipeline conversion diagnostics, compensation ROI modeling, and post-offer cohort onboarding governance.

- **Live Production URL (GitHub Pages):** https://narasimhamachineni.github.io/Talent-intelligence-dashboard/
- **Source Repository:** https://github.com/NarasimhaMachineni/Talent-intelligence-dashboard
- **Active Dataset Scope:** `122` verified candidate records across `9` specialized clinical roles (`4` functional domains), targeting a `15-Jul-2026` to `15-Sep-2026` (`62`-calendar-day) sourcing campaign.

---

## 2. System Architecture & Repository Inventory

### 2.1 End-to-End Architecture

```mermaid
flowchart TD
    subgraph DataLayer ["Data & Ingestion Layer"]
        A["data.js (recruitmentData: 122 records)"] --> N["normalizeRecord()"]
        X["Excel / CSV / TSV / JSON Import (SheetJS)"] --> P["parseWorkbookToObjects() / parsePastedRows()"]
        P --> N
        N --> M["masterData (In-Memory Dataset)"]
    end

    subgraph StateEngine ["State & Filter Engine"]
        M --> F["applyGlobalFilters() (activeRole, activeSearch)"]
        F --> FL["filtered Dataset"]
        M --> CD["getCardDataset(chartKey) (cardRoleOverrides)"]
    end

    subgraph AnalyticsUI ["Analytics & Directory Views"]
        FL --> KPI["updateKPIs() (9 Scorecards)"]
        CD --> C1["renderDashFunnel() (5-Tier SVG)"]
        CD --> C2["renderDashStatus() (Chart.js Bar)"]
        CD --> C3["renderDashFunction() (9-Role Alignment Table)"]
        CD --> C4["renderDashRole() (Chart.js Ranked Bar)"]
        CD --> C5["renderDashOnboard() (Chart.js Stage Bar)"]
        M --> C6["renderDashTrend() (Role Runway Timelines)"]
        M --> DIR["renderDirectoryTable() (12-Col Registry)"]
    end

    subgraph ModalsExport ["Strategic Suite, Exports & Assistant"]
        M --> EX["8 Executive Strategic Modals"]
        FL --> CSV["Export CSV & Executive PDF Deck"]
        M --> DOS["openDossierModal() (360° Candidate View)"]
        M --> BOT["initChatbot() / generateBotResponse()"]
    end
```

### 2.2 File & Asset Inventory

| File / Path | Role | Size |
| :--- | :--- | :---: |
| `index_source.html` | Primary modular HTML source template | `81,990 B` |
| `index.html` | Compiled modular entrypoint (served on GitHub Pages) | `82,208 B` |
| `index_standalone.html` | Bundled HTML with inlined CSS, `data.js`, `app.js`, and base64 logos | `541,002 B` |
| `styles.css` | Complete design token system, dark/light themes, layout, modal, and print CSS | `126,076 B` |
| `app.js` | Core dashboard engine (`initDashboardApp`), charts, modals, importer, and AI chatbot | `287,162 B` |
| `data.js` | Global `recruitmentData` JavaScript array (`122` candidate records) | `45,651 B` |
| `data.json` | Raw JSON representation of the `122` candidate records | `43,195 B` |
| `build_standalone.js` | Node.js build script compiling `index.html` and `index_standalone.html` | `3,445 B` |
| `server.js` | Minimal Node.js static server configured for port `8085` | `1,397 B` |
| `chart.min.js` | Local copy of Chart.js library | `205,399 B` |
| `lucide.min.js` | Local copy of Lucide Icons library | `419,264 B` |
| `logo-dark.png`, `logo-light.png`, `logo.png` | Brand logo assets for dark/light themes | `151–220 KB` |
| `documentation.html` | Browser-rendered documentation page using Marked.js and Mermaid | `29,997 B` |
| `parse_data.py`, `parse_all_raw.js`, `check_raw.js` | Offline raw-tab-data extraction utilities producing `data.json` / `data.js` | `0.5–10.5 KB` |
| `.github/workflows/deploy.yml` | GitHub Actions CI/CD workflow deploying to GitHub Pages | `53 lines` |
| `push_to_github.ps1` | Windows PowerShell helper script for force-pushing `main` | `2,000 B` |
| `.nojekyll`, `.gitignore`, `README.md` | GitHub Pages Jekyll bypass, Git ignore rules, and project overview | — |

### 2.3 External Runtime Dependencies (CDN)

Both `index.html` and `index_standalone.html` load:
- **Fonts:** Google Fonts (`Plus Jakarta Sans`, `Inter`)
- **Charts:** `https://cdn.jsdelivr.net/npm/chart.js`
- **Excel/Spreadsheet Parsing:** `https://cdn.jsdelivr.net/npm/xlsx@0.18.5/dist/xlsx.full.min.js` (SheetJS)
- **Icons:** `https://unpkg.com/lucide@latest`

---

## 3. Data Model, Normalization & Dataset Scope

### 3.1 Raw Record Schema (`data.js` / `data.json`)

Each entry in `recruitmentData` contains 14 fields:

| Field | Type | Description | Example |
| :--- | :---: | :--- | :--- |
| `sno` | `number` | Sequential candidate index (`1`–`123`, `122` total rows) | `2` |
| `name` | `string` | Candidate full name | `"Himabindu Gunikuntla"` |
| `function` | `string` | Source function label | `"Clinical Data"` |
| `role` | `string` | Specialist clinical discipline | `"External Data Manager"` |
| `interviewDate` | `string` | L1 technical screening date or status | `"14th July"` |
| `interview2` | `string` | L2 client evaluation completion indicator | `"Completed"` |
| `clientFeedback` | `string` | Client evaluation remark / feedback | `"Offer shortlisted"` |
| `presentCtcRaw` | `string` | Current annual compensation string | `"INR 9,80,000"` |
| `status` | `string` | Canonical hiring pipeline stage | `"Offered"` |
| `offeredCtcRaw` | `string` | Offered annual compensation string (INR) | `"1250000"` |
| `doj` | `string` | Target or actual date of joining | `"01-09-2026"` |
| `onboard` | `string` | Onboarding state (`"Onboarded"`, `"YTO"`, or `""`) | `"YTO"` |
| `skillGroup` | `string` | Technical skill stream | `"Clinical Data"` |
| `roleSelected` | `string` | Optional role override field | `""` |

### 3.2 Record Normalization (`normalizeRecord`)

At startup (and upon dataset import), `normalizeRecord(rawObj, idx)` strips non-alphanumeric characters from incoming column headers, formats `Date` instances as `DD-MM-YYYY`, and resolves fields using ordered alias lists:
- **`role`**: matches `role`, `specialistrole`, `specialization`, `position`, `stream`, `jobtitle`, `title` (normalizing case variants of `rave programmer` to `"RAVE Programmer"`).
- **`presentCtcRaw` / `offeredCtcRaw`**: parsed numerically by `parseCtc(v)`, stripping currency prefixes (`INR`, commas) so values like `"INR 9,80,000"` and `"1250000"` evaluate in INR before converting to LPA (`value / 100000`).
- **Derived Defaults**: populates `id` (`CLI-001` format if absent), `currentLocation` (default `"Bangalore Hub"`), `noticePeriod` (default `"30 Days Notice"`), and `experienceYears` (default `"6.0"`).

### 3.3 Functional Domain Grouping (`getFunctionalDomain`)

When `d.function` is generic (`"Clinical"` or `"Data Management"`), `getFunctionalDomain(d)` partitions roles into 4 functional streams:
1. **`Clinical Programming`**: roles containing `programmer` or `rave` (`RAVE Programmer`, `Report Programmer`, `Clinical Programmer`)
2. **`Data Management`**: roles containing `data manager`, `data reviewer`, `vendor`, `lab`, or `external`
3. **`Quality & UAT`**: roles containing `uat` or `tester`
4. **`Medical Coding`**: roles containing `coder` or `coding`

### 3.4 Verified Candidate Pool vs. Requisition Targets

| Specialist Role | Pool (`data.json`) | `ROLE_TARGETS` | Editorial Color Token |
| :--- | :---: | :---: | :--- |
| **RAVE Programmer** | 27 | 6 | `#1e3a8a` (Cobalt) |
| **Data Reviewer** | 23 | 7 | `#0f766e` (Aegean Teal) |
| **UAT Tester** | 19 | 5 | `#6366f1` (Amethyst) |
| **Lab Data Manager** | 16 | 3 | `#0284c7` (Cerulean) |
| **Vendor Data Manager** | 13 | 3 | `#c2410c` (Terracotta) |
| **External Data Manager** | 11 | 3 | `#059669` (Verdigris) |
| **Report Programmer** | 8 | 2 | `#d97706` (Ochre) |
| **Clinical Programmer** | 3 | 2 | `#4f46e5` (Indigo) |
| **Medical Coder** | 2 | 2 | `#475569` (Titanium) |
| **Total** | **122** | **33** | — |

---

## 4. User Interface & Functional Modules

### 4.1 Top Navigation Bar (`header.topbar`)

- **Brand Identity:** Theme-aware `RI8FIT` logo (`.logo-dark` / `.logo-light`).
- **View Switcher (`#viewNavGroup`):** Toggles between **`Analytics Matrix`** (`data-view="analytics"`) and **`Candidate Directory`** (`data-view="directory"`, displaying `#navDirCount`).
- **Global Controls:**
  - `#liveCounterBadge` / `#counterText`: Live filtered candidate counter.
  - `#dataSyncBtn` (`Import / Update`): Opens `#importModalOverlay`.
  - `#printBtn` (`Export PDF`): Renders and opens `#executiveReportModal`.
  - `#themeToggleBtn` (`Theme`): Instant toggle between Light (`data-theme="light"`) and Dark (`data-theme="dark"`), persisted in `localStorage` under `cdm_theme`.
  - `#exportCsvBtn` (`Export CSV`): Downloads `CDM_Recruitment_Report_<activeRole>_<YYYY-MM-DD>.csv` from `filtered`.

### 4.2 Executive KPI Strip (`section.kpi-grid`)

Nine animated KPI tiles driven by `updateKPIs()` and `animateValue()`:

| Tile ID | Label | Computation Logic in `updateKPIs()` |
| :--- | :--- | :--- |
| `#kpiTotal` | Total Pool | `filtered.length` (`122`) |
| `#kpiInterviewed` | L1 Interviewed | Non-empty `interviewDate` (`51`) |
| `#kpiL2` | L2 Completed | `interview2.toLowerCase() === 'completed'` (`29`) |
| `#kpiOffered` | Offered (Released) | `20` when `activeRole === 'ALL'`; otherwise `status === 'offered'` count |
| `#kpiOnboard` | Onboarded | `onboard.toLowerCase() === 'onboarded'` (`4`) |
| `#kpiYto` | Yet to Onboard | `16` when `activeRole === 'ALL'`; otherwise `onboard === 'yto'` count |
| `#kpiInterviewRejected` | Interview Rejection | Reject/drop records with a valid `interviewDate`, excluding `"No Show"` (`16`) |
| `#kpiCandidateRejected` | Candidate Rejection | Reject/drop records without an `interviewDate`, excluding `"No Show"` (`5`) |
| `#kpiOfferedCtc` | Avg Offered CTC ↗ | `12.16` LPA (`₹12.2 LPA`) when `activeRole === 'ALL'`; otherwise average positive `offeredCtcRaw`. Clicking `#kpiCtcTile` opens `#ctcModalOverlay` (`openCtcIntelligenceModal()`). |

### 4.3 Core Analytics Matrix (`#viewAnalytics` — 6 Synchronized Cards)

Each card supports **Studio Maximize Mode** via `.maximize-btn[data-chart]` opening `#studioModalOverlay` (`openStudioModal(type)`):

1. **Recruitment Funnel & Conversion (`#cardFunnel` / `renderDashFunnel`)**: 5-tier SVG funnel (`122 → 51 → 29 → 26 → 20`, `16.4% End-to-End`).
2. **Candidates by Status (`#cardStatus` / `renderDashStatus`)**: Horizontal Chart.js bar chart on `#dashStatusCanvas` across 8 status buckets.
3. **Role Requisition Alignment (`#cardFunction` / `renderDashFunction`)**: Interactive table comparing `ROLE_TARGETS` vs `Pool`, `L1`, `Offers`, and `Fulfill%` across all 9 specialist roles.
4. **Candidates by Role (`#cardRole` / `renderDashRole`)**: Ranked horizontal Chart.js bar chart on `#dashRoleCanvas`.
5. **Offer & Onboarding Breakdown (`#cardOnboard` / `renderDashOnboard`)**: Vertical Chart.js bar chart on `#dashOnboardCanvas` with `#onboardFilterToolbar` (`All Stages`, `Offers`, `Joined`, `YTO`, `Rejected`).
6. **Role Campaign Timelines (`#cardTrend` / `renderDashTrend`)**: `15-Jul → 15-Sep-2026` 62-day runway with `openOnTimeModal` and `openOverrunModal` drill-downs (`RAVE Programmer`, `Lab Data Manager`, `Report Programmer` marked `+15D Overrun`).

### 4.4 Candidate Directory & 360° Dossier (`#viewDirectory` & `#dossierModalOverlay`)

- **Searchable Master Table (`renderDirectoryTable`):** 12 columns (`#`, `Candidate Name`, `Specialist Role`, `Domain`, `L1 Interview Date`, `L2 Round 2`, `Feedback / Status`, `Present CTC`, `Offered CTC`, `Hike`, `Milestone`, `Action`).
- **Instant Filtering (`#dirSearchInput`):** Searches across 10 candidate fields.
- **360° Candidate Dossier (`openDossierModal`):** Displays initials avatar, 5-step milestone stepper (`1. Sourced` → `2. L1 Screening` → `3. L2 Client` → `4. Offer Extended` → `5. Onboarded`), compensation hike, and copy-to-clipboard brief (`#dossierCopyBtn`).

---

## 5. Executive Strategic Suite (8 Intelligence Modules) & Modals

Triggered from `#execToolsBar`:

| # | Button ID | Module Name | Modal ID | Key Capabilities |
| :-: | :--- | :--- | :--- | :--- |
| 1 | `#btnNoticeRadar` | **Notice Period & Fast Joiners** | `#noticeRadarModal` | Static breakdown across `≤15d` (`18`), `30d` (`45`), `60d` (`38`), and `90d` (`21`) notice buckets (`51.6%` fast-track `≤30` days). |
| 2 | `#btnOfferRiskRadar` | **Offer Risk & Retention Radar** | `#offerRiskRadarModal` | Scores released offers & shortlists (`54`–`100` retention confidence); includes interactive **Notice Buyout ROI Simulator** (`1`/`2`/`3` candidates at `₹85,000`/candidate saving `16` days each and preserving `₹24.0L` per candidate). |
| 3 | `#btnTimeToFill` | **15-Sep Goals & Closure** | `#timeToFillModal` | Tracks role closure progress toward the `15-Sep-2026` baseline (`12-Sep-2026` projected finish). |
| 4 | `#btnSlaRadar` | **Interview Speed & SLA** | `#slaRadarModal` | `94.2%` SVG velocity gauge, 4 stage TAT benchmarks (`4.2d / 5.8d / 3.1d / 28.4d`), and 9-role turnaround table. |
| 5 | `#btnInterviewAnalytics` | **Client Feedback Analytics** | `#interviewAnalyticsModal` | Breakdown of Confirmed Offers, Shortlisted, Awaiting Feedback, and Rejected + `Generate Offer Letter` (`printCandidateOfferMemo`) actions. |
| 6 | `#btnTalentTelemetry` | **Talent Pool & Roles** | `#talentTelemetryModal` | Live pool percentages across all 9 roles and 4 functional stream totals. |
| 7 | `#btnBudgetOptimizer` | **Compensation & Savings** | `#budgetOptimizerModal` | Committed payroll, `8.33%` direct-sourcing agency fee savings, per-candidate inspector (`#budgetCandSelect`), and min/avg/max CTC per role. |
| 8 | `#btnOnboardingFlightDeck` | **Cohort Onboarding Tracker** | `#onboardingFlightDeckModal` | Day-1 readiness index (`96.4%`) and cohort filters (`ALL`, `JOINED`, `SEP`, `OCT`, `NOV`). |

Additional modals: `#ctcModalOverlay`, `#executiveReportModal`, `#offerBriefModal`, `#geoHubsModal`, `#skillMatrixModal`, `#seniorityMatrixModal`, `#timelineOverrunModal`, and `#timelineOnTimeModal`.

---

## 6. Dynamic Dataset Importer & Ri8Fit AI Assistant

- **Dataset Importer (`#importModalOverlay`):** Supports `.xlsx`, `.xls`, `.csv`, `.tsv`, `.json` via SheetJS (`parseWorkbookToObjects`), tab/comma clipboard paste (`parsePastedRows`), `replace` or `append` modes, and downloadable template `CDM_Candidate_Import_Template.csv`.
- **Ri8Fit AI Assistant (`initChatbot`):** Floating assistant (`#btnAiChatbotTrigger` / `#aiChatbotPanel`) with 7 quick-query chips and 14 rule-based intents (`generateBotResponse`) covering `#sno`/name dossier lookups, campaign summary, role queries, notice periods, CTC/ROI, Ri8Fit Match Score weights (`35%` EDC, `25%` Regulatory, `15%` Seniority, `15%` Availability, `10%` CTC), shortlisted offers, cohorts, bottlenecks, and exports.

---

## 7. Design System, Themes & Visual Effects

- **Themes (`styles.css`):** Dark theme (`:root`, `--bg-app: #001122`, `--bg-card: #01162b`, `--border-focus: #00e5ff`) and Light theme (`[data-theme="light"]`, `--bg-app: #f8fafc`, `--bg-card: #ffffff`, `--border-focus: #2563eb`), persisted via `localStorage.getItem('cdm_theme')`.
- **Visual Engine (`app.js`):** `#bgParticleCanvas` (max `40` floating nodes, mouse repulsion), `initSpotlight()` radial hover glow, button ripple effects, and `animateValue()` cubic ease-out counters.

---

## 8. Build, Local Execution & CI/CD Deployment

- **Build Bundles:** `node build_standalone.js` generates cache-busted `index.html` and self-contained `index_standalone.html` from `index_source.html`.
- **Local Preview:** Open `index_standalone.html` directly, update `DIR` in `server.js` to `__dirname` and run `node server.js` (`http://localhost:8085/`), or serve static files via an HTTP listener on port `8085`.
- **CI/CD (`.github/workflows/deploy.yml`):** Runs on push to `main` (`actions/checkout@v4` → `setup-node@v4` → `node build_standalone.js` → entrypoint checks → `configure-pages@v5` → `upload-pages-artifact@v3` → `deploy-pages@v4`).

---

## 9. Known Implementation Notes & Maintenance Checklist

1. **Hardcoded Local Paths:** `server.js`, `check_raw.js`, `parse_all_raw.js`, and `parse_data.py` still reference `C:/Users/lucky/.gemini/antigravity/scratch/cdm_recruitment_dashboard` and should be updated to relative paths.
2. **Legacy Repository Links:** `README.md`, `documentation.html`, and `push_to_github.ps1` still reference `Narasimha755` instead of `NarasimhaMachineni`, and the embedded Markdown pie chart lists outdated per-role counts rather than the live `data.json` distribution.
3. **Target & KPI Calibration:** In `app.js`, `ROLE_TARGETS` sums to `33`, whereas `renderTimeToFill()` uses a static `fulfillmentData` array summing to `27`, and `updateKPIs()` pins `#kpiOffered` (`20`), `#kpiYto` (`16`), and `#kpiOfferedCtc` (`12.16`) when `activeRole === 'ALL'`.
4. **CDN Script Tags in Standalone Build:** `index_standalone.html` still loads `chart.js`, `xlsx`, and `lucide` via CDN tags on lines 16–18 while `chart.min.js` and `lucide.min.js` exist locally in the repository.
5. **Unused Card Portal Mapping:** `initCardDeepModalPortals()` in `app.js` binds legacy IDs (`btnExpandFunnel`, `btnExpandStatus`, etc.) not present in `index.html`, where card expand buttons use `.maximize-btn[data-chart]` to open `#studioModalOverlay`.
