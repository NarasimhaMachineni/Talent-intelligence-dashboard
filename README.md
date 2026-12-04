# Talent Intelligence Executive Command Center (`Ri8Fit`)

**Clinical Data Management Recruitment Analytics, Pipeline Telemetry, and Decision Platform**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-2563eb?style=for-the-badge&logo=github)](https://narasimhamachineni.github.io/Talent-intelligence-dashboard/)
[![Standalone Bundle](https://img.shields.io/badge/Bundle-Standalone%20HTML-059669?style=for-the-badge&logo=html5)](https://narasimhamachineni.github.io/Talent-intelligence-dashboard/index_standalone.html)
[![Documentation PDF](https://img.shields.io/badge/Docs-Download%20PDF-dc2626?style=for-the-badge&logo=readthedocs)](https://narasimhamachineni.github.io/Talent-intelligence-dashboard/Talent_Intelligence_Dashboard_Documentation.pdf)
[![Architecture](https://img.shields.io/badge/Architecture-Client--Side%20SPA-4f46e5?style=for-the-badge)](https://github.com/NarasimhaMachineni/Talent-intelligence-dashboard)
[![Domain](https://img.shields.io/badge/Domain-Clinical%20Data%20Management-0284c7?style=for-the-badge)](https://github.com/NarasimhaMachineni/Talent-intelligence-dashboard)

---

## Table of Contents

1. [Overview and Purpose](#1-overview-and-purpose)
2. [System Architecture and Data Flow](#2-system-architecture-and-data-flow)
3. [Topbar Controls and Global Navigation](#3-topbar-controls-and-global-navigation)
4. [Executive KPI Scorecard Strip](#4-executive-kpi-scorecard-strip)
5. [Core Analytics Matrix (6 Interactive Visualizations)](#5-core-analytics-matrix-6-interactive-visualizations)
6. [Studio Maximize Mode](#6-studio-maximize-mode)
7. [Executive Strategic Suite (8 Intelligence Modules)](#7-executive-strategic-suite-8-intelligence-modules)
8. [Candidate Directory and 360-Degree Talent Dossier](#8-candidate-directory-and-360-degree-talent-dossier)
9. [Dynamic Dataset Importer and Export Pipelines](#9-dynamic-dataset-importer-and-export-pipelines)
10. [Ri8Fit AI Talent Assistant](#10-ri8fit-ai-talent-assistant)
11. [Input Data Schema and Normalization](#11-input-data-schema-and-normalization)
12. [Design System and Theme Engine](#12-design-system-and-theme-engine)
13. [Project Structure, Local Setup, and Deployment](#13-project-structure-local-setup-and-deployment)

---

## 1. Overview and Purpose

The **Talent Intelligence Executive Command Center (`Ri8Fit`)** is a client-side single-page application (SPA) built to support **Clinical Data Management (CDM)** recruitment operations across CROs, biotech firms, and pharmaceutical sponsors.

It brings together sourcing funnel analytics, client interview progression, role requisition alignment, compensation and agency-savings governance, attrition risk scoring, cohort onboarding readiness, live spreadsheet ingestion, and candidate-level 360-degree dossiers inside a responsive browser interface with zero backend dependencies.

### Core Functional Highlights
- **Real-Time Analytics Matrix:** Six synchronized visualizations covering funnel yield, status segmentation, role targets, role volume, onboarding stages, and campaign timelines.
- **Executive Strategic Suite:** Eight dedicated deep-dive intelligence modals for notice periods, offer reneging risk and buyout simulation, fulfillment forecasting, interview turnaround SLAs, client feedback, role telemetry, compensation ROI, and cohort onboarding.
- **Searchable Candidate Directory & Dossiers:** Interactive master table with multi-field filtering and a 5-step milestone dossier modal per candidate.
- **Live Spreadsheet Sync:** Upload `.xlsx`, `.xls`, `.csv`, `.tsv`, or `.json` files (or paste tabular rows directly from Excel) to refresh the entire dashboard on the fly.
- **Built-In Conversational Assistant:** Client-side AI assistant for quick lookups on candidates, funnel metrics, notice availability, compensation, and role coverage.
- **Instant Theme & Export Engine:** Zero-lag Light/Dark theme switching, filtered CSV export, and printable A4 C-Suite Briefing PDF generation.

---

## 2. System Architecture and Data Flow

The application separates dataset ingestion, normalization/filtering, analytics rendering, strategic modals, and static bundling:

```mermaid
flowchart TD
    subgraph Ingestion ["Data and Ingestion Layer"]
        A["data.js (Default Dataset)"] --> N["normalizeRecord()"]
        X["Excel / CSV / TSV / JSON Upload or Paste"] --> P["parseWorkbookToObjects() / parsePastedRows()"]
        P --> N
        N --> M["masterData In-Memory Store"]
    end

    subgraph State ["State and Filter Engine"]
        M --> F["applyGlobalFilters()"]
        F --> FL["filtered Active Subset"]
        M --> CD["getCardDataset(chartKey)"]
    end

    subgraph Views ["Presentation and Analytics Engine (app.js)"]
        FL --> KPI["updateKPIs() (9 Scorecards)"]
        CD --> C1["6 Core Analytics Cards + Studio Mode"]
        M --> MOD["8 Executive Strategic Modals"]
        M --> DIR["Candidate Directory + 360 Dossier"]
        FL --> EXP["CSV Export + Printable PDF Deck"]
        M --> BOT["Ri8Fit AI Talent Assistant"]
    end

    subgraph Delivery ["Build and Deployment Pipeline"]
        SRC["index_source.html + styles.css + app.js + data.js"] --> BLD["build_standalone.js"]
        BLD --> OUT["index.html and index_standalone.html"]
        OUT --> GHA["GitHub Actions (deploy.yml)"]
        GHA --> WEB["GitHub Pages Hosting"]
    end
```

### Runtime Dependencies
- **Charts:** Chart.js (`chart.js` / local `chart.min.js`)
- **Spreadsheet Parsing:** SheetJS (`xlsx`)
- **Icons:** Lucide Icons (`lucide` / local `lucide.min.js`)
- **Typography:** Google Fonts (`Plus Jakarta Sans`, `Inter`)

---

## 3. Topbar Controls and Global Navigation

The fixed command header (`header.topbar`) provides global workspace controls:

| Control | Element ID / Selector | Function |
| :--- | :--- | :--- |
| **Brand Logo** | `.brand-group` | Displays theme-aware `RI8FIT` branding (`.logo-dark` / `.logo-light`). |
| **View Switcher** | `#viewNavGroup` | Switches between **`Analytics Matrix`** (`#viewAnalytics`) and **`Candidate Directory`** (`#viewDirectory`). |
| **Live Record Counter** | `#liveCounterBadge` | Displays the active candidate count reflected across filters and imported datasets. |
| **Import / Update** | `#dataSyncBtn` | Opens the Dynamic Excel / CSV / Paste Dataset Importer modal (`#importModalOverlay`). |
| **Export PDF** | `#printBtn` | Generates and opens the C-Suite Executive Briefing Deck modal (`#executiveReportModal`) with print-to-PDF support. |
| **Theme Toggle** | `#themeToggleBtn` | Switches between Light and Dark themes instantaneously, persists preference in `localStorage`, and redraws all charts. |
| **Export CSV** | `#exportCsvBtn` | Downloads the currently filtered candidate dataset as a CSV file (`CDM_Recruitment_Report_<role>_<date>.csv`). |

---

## 4. Executive KPI Scorecard Strip

Positioned at the top of the **Analytics Matrix** (`section.kpi-grid`), nine animated scorecard tiles (`animateValue`) compute metrics dynamically from the active filtered pool:

1. **Total Pool (`#kpiTotal`):** Count of active candidate profiles in the current filter scope.
2. **L1 Interviewed (`#kpiInterviewed`):** Candidates with a recorded L1 technical screening date.
3. **L2 Completed (`#kpiL2`):** Candidates marked completed in Client L2 evaluation.
4. **Offered (Released) (`#kpiOffered`):** Candidates with confirmed released offers.
5. **Onboarded (`#kpiOnboard`):** Candidates marked onboarded and actively deployed.
6. **Yet to Onboard (`#kpiYto`):** Accepted offers awaiting their scheduled Date of Joining (DOJ).
7. **Interview Rejection (`#kpiInterviewRejected`):** Candidates rejected or dropped after completing an interview stage (excluding no-shows).
8. **Candidate Rejection (`#kpiCandidateRejected`):** Candidates screened out prior to an interview stage (excluding no-shows).
9. **Avg Offered CTC (`#kpiOfferedCtc` / `#kpiCtcTile`):** Average offered annual compensation (in LPA). Clicking this tile opens the **Executive Compensation & CTC Intelligence Modal** (`#ctcModalOverlay`).

---

## 5. Core Analytics Matrix (6 Interactive Visualizations)

The primary grid (`main.dashboard-matrix`) displays six synchronized analytical cards:

1. **Recruitment Funnel & Conversion (`#cardFunnel` / `renderDashFunnel`)**
   - Renders a custom 5-tier SVG trapezoid funnel tracking progression and conversion percentages across **Total Sourced → L1 Screened → L2 Cleared → Offered & Shortlisted → Joined / Yet to Onboard**.
2. **Candidates by Status (`#cardStatus` / `renderDashStatus`)**
   - Horizontal Chart.js bar chart classifying candidates into mutually exclusive status buckets: `Sourced Pool (Awaiting L1)`, `Offered`, `Offer Shortlisted`, `Waiting Feedback`, `L1 / L2 Active Pipeline`, `Interview Rejection`, `Candidate Rejection`, and `No Show`.
3. **Role Requisition Alignment (`#cardFunction` / `renderDashFunction`)**
   - Sticky-header/sticky-footer summary table comparing configured role targets (`ROLE_TARGETS`) against sourced pool size, L1 completions, offers/shortlists, and fulfillment percentage. Clicking any role row filters the dashboard to that role.
4. **Candidates by Role (`#cardRole` / `renderDashRole`)**
   - Ranked horizontal Chart.js bar chart showing candidate volume across specialized clinical disciplines using role-specific palette colors (`ROLE_COLORS`).
5. **Offer & Onboarding Breakdown (`#cardOnboard` / `renderDashOnboard`)**
   - Vertical Chart.js bar chart comparing Offers Released, Onboarded (Joined), Yet to Onboard, and Rejections, with an in-card filter toolbar (`#onboardFilterToolbar`) to isolate `All Stages`, `Offers`, `Joined`, `YTO`, or `Rejected`.
6. **Role Campaign Timelines (`#cardTrend` / `renderDashTrend`)**
   - Tracks role execution runways across four campaign milestone gates (`Launch`, `L1 Gate`, `L2 Cleared`, `Target Close`), distinguishing on-time tracks from extended/overrun tracks and providing click-through modals (`openOnTimeModal` / `openOverrunModal`).

---

## 6. Studio Maximize Mode

Every card in the Analytics Matrix includes a maximize trigger (`.maximize-btn`) wired to `openStudioModal(type)`:

- Opens `#studioModalOverlay` with a full-stage Chart.js or SVG visualization (`studioFunnel`, `studioStatus`, `studioFunction`, `studioRole`, `studioOnboard`, `studioTrend`).
- Includes an independent role selector (`#studioGlobalRoleSelect` / `#sGenericRoleSelect`) so reviewers can slice an individual chart by specialist role without affecting the main dashboard view.
- Provides card-specific sidebar controls (`#studioControlsSidebar`) and tabular data breakdowns.

---

## 7. Executive Strategic Suite (8 Intelligence Modules)

Located above the KPI strip (`#execToolsBar`), eight dedicated modules provide deep-dive operational diagnostics:

1. **Notice Period & Fast Joiners (`#btnNoticeRadar` / `#noticeRadarModal`):**
   - Groups candidate availability into `<=15 Days`, `30 Days`, `60 Days`, and `90 Days` buckets, highlighting fast-track readiness and buyout eligibility.
2. **Offer Risk & Retention Radar (`#btnOfferRiskRadar` / `#offerRiskRadarModal`):**
   - Evaluates attrition/reneging risk across offered and shortlisted candidates based on notice duration, joining status, and market competitiveness (`low`, `med`, `high` tiers), and includes an interactive **Notice Period Buyout & Study Acceleration Simulator** (`1`, `2`, or `3` candidate buyout scenarios calculating investment, calendar days accelerated, delay cost preserved, and ROI multiplier).
3. **Goals & Closure Tracker (`#btnTimeToFill` / `#timeToFillModal`):**
   - Tracks role-by-role requisition targets, offers released, final shortlists, and projected closure dates against the campaign deadline.
4. **Interview Speed & SLA (`#btnSlaRadar` / `#slaRadarModal`):**
   - Displays an SVG SLA velocity gauge alongside stage-by-stage turnaround time (TAT) cards (`Sourcing -> L1`, `L1 -> L2`, `L2 -> Offer`, `Offer -> Day-1 Onboarding`) and a per-role SLA speed matrix.
5. **Client Feedback Analytics (`#btnInterviewAnalytics` / `#interviewAnalyticsModal`):**
   - Categorizes evaluation results into Confirmed Releases, Offer Shortlisted, Awaiting Feedback, and Client Rejections, with one-click offer letter memo generation (`printCandidateOfferMemo`) for shortlisted candidates.
6. **Talent Pool & Roles (`#btnTalentTelemetry` / `#talentTelemetryModal`):**
   - Computes live role distribution percentages and summarizes talent across four functional streams (`Data Management`, `Clinical Programming`, `Quality & UAT`, `Medical Coding`).
7. **Compensation & Savings (`#btnBudgetOptimizer` / `#budgetOptimizerModal`):**
   - Computes total committed annual payroll, calculates direct-sourcing cost avoidance (8.33% external agency fee savings), offers an interactive per-candidate compensation/hike/savings inspector (`#budgetCandSelect`), and displays role-wise minimum, average, and maximum CTC ranges.
8. **Cohort Onboarding Tracker (`#btnOnboardingFlightDeck` / `#onboardingFlightDeckModal`):**
   - Tracks confirmed joiners across active and upcoming joining cohorts (`Joined`, `Sep`, `Oct`, `Nov`) with interactive cohort filter cards, a Day-1 operational readiness checklist (IT hardware, BGV clearance, EDC platform access, client orientation), and a filterable joiner roster.

### Supplementary Built-In Modals
- **Executive Compensation & CTC Intelligence (`#ctcModalOverlay`):** Segments offers into four CTC tiers (`<10L`, `10–15L`, `15–20L`, `>20L`) with a sortable offer table linked directly to candidate dossiers.
- **C-Suite Executive Briefing Deck (`#executiveReportModal`):** Renders a structured executive dossier with funnel metrics, cohort readiness, and shortlisted action items, paired with `window.printExecutiveReportDoc()` for formatted A4 printing.
- **Executive Offer Brief & Email Drafter (`#offerBriefModal`):** Generates copyable leadership approval and candidate communication summaries.
- **Diagnostic Reference Modals:** Candidate Geography & Hub Heatmap (`#geoHubsModal`), EDC Platform & Technical Skill Matrix (`#skillMatrixModal`), Seniority & Experience Matrix (`#seniorityMatrixModal`), and Timeline On-Time / Overrun views (`#timelineOnTimeModal`, `#timelineOverrunModal`).

---

## 8. Candidate Directory and 360-Degree Talent Dossier

### Verified Candidate Registry (`#viewDirectory`)
- **12-Column Master Table (`renderDirectoryTable`):** Displays `#`, `Candidate Name`, `Specialist Role`, `Domain`, `L1 Interview Date`, `L2 Round 2`, `Feedback / Status`, `Present CTC`, `Offered CTC`, `Hike`, `Milestone`, and `Action` (`View Profile`).
- **Instant Multi-Field Search (`#dirSearchInput`):** Live-filters rows across candidate name, role, status, client feedback, function, functional domain, onboarding status, interview date, present CTC, and offered CTC.
- **Automated Calculations:** Dynamically computes percentage salary hikes when both present and offered CTC values exist and assigns color-coded status and milestone badges.

### 360-Degree Candidate Talent Dossier (`openDossierModal`)
Clicking any row or `View Profile` button opens `#dossierModalOverlay`:
- Displays candidate initials avatar, role header, record number, and a **Copy Candidate Brief** button (`#dossierCopyBtn`).
- Renders a **5-Step Hiring Milestone Stepper**: `1. Sourced` → `2. L1 Screening` → `3. L2 Client` → `4. Offer Extended` → `5. Onboarded`.
- Displays functional domain classification, compensation delta, notice availability, and evaluation state.

---

## 9. Dynamic Dataset Importer and Export Pipelines

### Live Dataset Importer (`#importModalOverlay`)
Opened via **Import / Update** (`#dataSyncBtn`):
- **Spreadsheet Upload (`handleFileRead`):** Supports `.xlsx`, `.xls`, `.csv`, `.tsv`, and `.json` files via **SheetJS (`XLSX`)**. `parseWorkbookToObjects()` automatically scans the first 15 rows of every sheet to detect candidate/role/status headers and selects the sheet with the largest valid dataset.
- **Clipboard Paste (`parsePastedRows`):** Accepts tab-delimited or comma-delimited text copied directly from Excel or Google Sheets, supporting both headered sheets and positional column fallback.
- **Update Modes:** Supports **Replace** (replaces `masterData` completely) or **Append** (adds new rows and re-indexes `sno`), automatically rebuilding role selectors, KPIs, all charts, and the directory table.
- **Sample CSV Template (`#downloadTemplateBtn`):** Downloads `CDM_Candidate_Import_Template.csv` with the expected header structure.

### Export Pipelines
- **CSV Export (`#exportCsvBtn`):** Exports all records in the active `filtered` dataset with 13 normalized columns.
- **PDF Briefing Deck (`#printBtn`):** Opens the formatted Executive Briefing modal and prints an A4 executive PDF report via `window.printExecutiveReportDoc()`.

---

## 10. Ri8Fit AI Talent Assistant

Anchored in the bottom-right corner (`#btnAiChatbotTrigger` / `#aiChatbotPanel`), `initChatbot()` provides an interactive rule-based natural-language assistant (`generateBotResponse`) with 7 quick-suggestion chips (`.chip-suggestion`) and 14 intent handlers:

- **Candidate Lookups:** Retrieves full candidate dossiers by serial number (e.g. `#24`) or candidate name.
- **Campaign Summary Queries:** Computes live totals from `masterData` across funnel stages, offers, shortlists, and onboarding status.
- **Specialist Role Queries:** Breaks down target coverage, pipeline size, and domain scope for each clinical role.
- **Notice Period & Fast Joiners:** Summarizes notice buckets and buyout feasibility.
- **Compensation & ROI Queries:** Explains committed payroll, hike calibration, and agency fee avoidance.
- **Ri8Fit Match Score Explanation:** Explains the weighted scoring criteria (`35%` EDC Software Competency, `25%` Protocol/Regulatory Alignment, `15%` Experience Tier, `15%` Notice Availability Fit, `10%` CTC Budget Alignment).
- **Shortlist, Cohorts, Bottlenecks, CDM Overview & Export Help.**

---

## 11. Input Data Schema and Normalization

`normalizeRecord(rawObj, idx)` uses flexible header matching (`getVal(aliases, defaultVal)`), stripping spaces and punctuation when importing spreadsheets or JSON objects:

| Canonical Field | Accepted Column Aliases | Role in Dashboard |
| :--- | :--- | :--- |
| `sno` | `sno`, `snumber`, `id`, `candidateid` | Candidate record number & lookup key |
| `name` | `name`, `candidatename`, `candidate`, `person`, `fullname` | Candidate display name & directory search |
| `function` | `function`, `functionaldomain`, `domain`, `dept`, `department` | Source domain label |
| `role` | `role`, `specialistrole`, `specialization`, `position`, `stream`, `jobtitle`, `title` | Specialist role grouping & target alignment |
| `interviewDate` | `interviewdate`, `l1date`, `l1interviewdate`, `round1`, `r1`, `date`, `interview1` | L1 screening detection & date display |
| `interview2` | `interview2`, `l2round2`, `l2date`, `round2`, `r2`, `interview2date` | L2 completion tracking (`Completed`) |
| `clientFeedback` | `clientfeedback`, `feedback`, `clientstatus`, `remarks`, `clientfeedbackstatus` | Evaluation feedback & shortlist matching |
| `status` | `status`, `candidatestatus`, `state`, `finalstatus` | Primary funnel & status bucket classification |
| `presentCtcRaw` | `presentctcraw`, `presentctc`, `currentctc`, `presentsalary`, `existingctc` | Base compensation (parsed via `parseCtc()`) |
| `offeredCtcRaw` | `offeredctcraw`, `offeredctc`, `offeredctcnr`, `approvedctc`, `offeredsalary`, `finalctc` | Offered CTC, average CTC, payroll & hike % |
| `doj` | `doj`, `dateofjoining`, `joiningdate`, `dojdate` | Joining date & cohort assignment (`DD-MM-YYYY`) |
| `onboard` | `onboard`, `onboarding`, `onboardingstatus`, `joined` | `Onboarded` vs `YTO` classification |
| `skillGroup` | `skillgroup`, `skill`, `primaryskill`, `skills` | Technical skill stream tag |
| `currentLocation` | `currentlocation`, `city`, `location`, `locationhub`, `basecity` | Location hub metadata (default: `Bangalore Hub`) |
| `noticePeriod` | `noticeperiod`, `notice`, `availability`, `joiningtime` | Risk & availability scoring (default: `30 Days Notice`) |
| `experienceYears` | `experienceyears`, `exp`, `experience`, `totalexp`, `yrsofexp` | Experience profile field (default: `6.0`) |

### Functional Domain Classification (`getFunctionalDomain`)
Generic `function` values are mapped automatically into four clinical domains based on role keywords:
- **`Clinical Programming`** (`programmer`, `rave`)
- **`Data Management`** (`data manager`, `data reviewer`, `vendor`, `lab`, `external`)
- **`Quality & UAT`** (`uat`, `tester`)
- **`Medical Coding`** (`coder`, `coding`)

---

## 12. Design System and Theme Engine

Defined in [`styles.css`](styles.css) with instant switching between Light (`data-theme="light"`, initial default in `index.html`) and Dark (`data-theme="dark"`):

| CSS Token | Light Theme (`[data-theme="light"]`) | Dark Theme (`:root`) | Purpose |
| :--- | :--- | :--- | :--- |
| `--bg-app` | `#f8fafc` | `#001122` | Page background canvas |
| `--bg-card` | `#ffffff` | `#01162b` | Card & modal panel background |
| `--bg-surface` | `#f1f5f9` | `#011224` | Recessed table headers & nested surfaces |
| `--border` | `#e2e8f0` | `rgba(0, 229, 255, 0.08)` | Card & table borders |
| `--border-focus` | `#2563eb` | `#00e5ff` | Active focus & input ring highlight |
| `--text-primary` | `#0f172a` | `#f8fafc` | Primary headings & metric values |
| `--text-secondary` | `#334155` | `#cbd5e1` | Body & secondary descriptions |
| `--text-muted` | `#64748b` | `#8fa0b5` | Captions, table headers & subtle labels |

### Interactive Visual Engine (`app.js`)
- **Ambient Particle Grid (`#bgParticleCanvas`):** Renders up to 40 connected animated particles via `requestAnimationFrame` with delta-time clamping and cursor proximity interaction.
- **Card Spotlight & Ripples (`initSpotlight`):** Cursor-tracking radial highlights on `.chart-card` / `.kpi-box` elements and click ripple effects on interactive controls.
- **Animated Counters (`animateValue`):** Cubic ease-out transitions on KPI scorecards.

---

## 13. Project Structure, Local Setup, and Deployment

### Core Project Structure

```text
Talent-intelligence-dashboard/
├── .github/workflows/deploy.yml   # GitHub Actions Pages build & deployment pipeline
├── .gitignore                     # Git ignore rules
├── .nojekyll                      # Bypasses Jekyll processing on GitHub Pages
├── index_source.html              # Primary HTML source template
├── index.html                     # Compiled modular entrypoint
├── index_standalone.html          # Portable HTML bundle (inlined CSS, JS, base64 logos)
├── styles.css                     # Design tokens, dark/light themes, layout & print styles
├── app.js                         # Core analytics, charts, modals, importer & AI engine
├── data.js                        # Default candidate dataset module (recruitmentData)
├── data.json                      # JSON dataset file
├── chart.min.js                   # Local Chart.js asset
├── lucide.min.js                  # Local Lucide Icons asset
├── logo-dark.png                  # Dark-theme brand logo
├── logo-light.png                 # Light-theme brand logo
├── logo.png                       # Primary brand logo
├── build_standalone.js            # Compiles index.html & index_standalone.html from source
├── server.js                      # Zero-dependency Node.js static file server (port 8085)
├── documentation.html             # HTML documentation viewer
├── parse_data.py                  # Raw dataset parser utility (Python)
├── parse_all_raw.js               # Raw dataset parser utility (Node.js)
├── check_raw.js                                     # Raw dataset verification helper
├── Talent_Intelligence_Dashboard_Documentation.pdf  # Downloadable full platform documentation PDF
└── README.md                                        # Dashboard documentation
```

### Running Locally

1. **Live Web Deployment:** Open https://narasimhamachineni.github.io/Talent-intelligence-dashboard/
2. **Direct Portable File:** Open [`index_standalone.html`](index_standalone.html) in any modern browser.
3. **Node.js Development Server:**
   ```bash
   node server.js
   # Open http://localhost:8085/ (override port via PORT=8090 node server.js)
   ```
4. **Windows PowerShell Server (No Node.js Required):**
   Run inside the project root directory:
   ```powershell
   $root = (Get-Location).Path
   $mime = @{ '.html'='text/html; charset=utf-8'; '.css'='text/css; charset=utf-8'; '.js'='application/javascript; charset=utf-8'; '.json'='application/json'; '.png'='image/png'; '.svg'='image/svg+xml'; '.ico'='image/x-icon' }
   $listener = New-Object System.Net.HttpListener
   $listener.Prefixes.Add("http://localhost:8085/")
   $listener.Start()
   Write-Host "Serving $root at http://localhost:8085/"
   try {
     while ($listener.IsListening) {
       $ctx = $listener.GetContext()
       $rel = [Uri]::UnescapeDataString($ctx.Request.Url.AbsolutePath).TrimStart('/')
       if (-not $rel) { $rel = 'index.html' }
       $file = [IO.Path]::GetFullPath((Join-Path $root ($rel -replace '/', '\')))
       if ($file.StartsWith($root, [StringComparison]::OrdinalIgnoreCase) -and (Test-Path $file -PathType Leaf)) {
         $ext = [IO.Path]::GetExtension($file).ToLower()
         $ctx.Response.ContentType = if ($mime[$ext]) { $mime[$ext] } else { 'application/octet-stream' }
         $bytes = [IO.File]::ReadAllBytes($file)
         $ctx.Response.OutputStream.Write($bytes, 0, $bytes.Length)
       } else { $ctx.Response.StatusCode = 404 }
       $ctx.Response.OutputStream.Close()
     }
   } finally {
     $listener.Stop()
     $listener.Close()
   }
   ```
5. **Python HTTP Server:**
   ```bash
   python -m http.server 8085
   # Open http://localhost:8085/
   ```

### Rebuilding Production Bundles
After editing [`index_source.html`](index_source.html), [`styles.css`](styles.css), [`app.js`](app.js), or [`data.js`](data.js):
```bash
node build_standalone.js
```
This regenerates [`index.html`](index.html) (with `?v=<timestamp>` cache-busters) and [`index_standalone.html`](index_standalone.html) (with inlined styles, scripts, and base64 logos).

### Automated CI/CD Deployment ([`.github/workflows/deploy.yml`](.github/workflows/deploy.yml))
Pushes to `main` automatically run `node build_standalone.js`, verify all required entrypoints (`index.html`, `index_standalone.html`, `styles.css`, `app.js`, `data.js`), and deploy the site to GitHub Pages:
- **Live Dashboard:** https://narasimhamachineni.github.io/Talent-intelligence-dashboard/
- **Standalone Bundle:** https://narasimhamachineni.github.io/Talent-intelligence-dashboard/index_standalone.html
- **Full Documentation (PDF):** https://narasimhamachineni.github.io/Talent-intelligence-dashboard/Talent_Intelligence_Dashboard_Documentation.pdf (or [`Talent_Intelligence_Dashboard_Documentation.pdf`](Talent_Intelligence_Dashboard_Documentation.pdf))
- **Repository:** https://github.com/NarasimhaMachineni/Talent-intelligence-dashboard
