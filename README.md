# Talent Intelligence Executive Command Center (`Ri8Fit`)

**Next-Generation Clinical Data Management Recruitment Intelligence & Decision Engine**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-2563eb?style=for-the-badge&logo=github)](https://narasimhamachineni.github.io/Talent-intelligence-dashboard/)
[![Standalone Bundle](https://img.shields.io/badge/Bundle-Standalone%20HTML-059669?style=for-the-badge&logo=html5)](https://narasimhamachineni.github.io/Talent-intelligence-dashboard/index_standalone.html)
[![Leadership Report](https://img.shields.io/badge/Report-Leadership%20Briefing-4f46e5?style=for-the-badge&logo=readthedocs)](https://narasimhamachineni.github.io/Talent-intelligence-dashboard/LEADERSHIP_SUBMISSION_DOCUMENT.html)
[![Candidate Records](https://img.shields.io/badge/Verified%20Candidates-122%20Profiles-6366f1?style=for-the-badge)](https://narasimhamachineni.github.io/Talent-intelligence-dashboard/)
[![Clinical Roles](https://img.shields.io/badge/Specialized%20Roles-9%20Streams-d97706?style=for-the-badge)](https://narasimhamachineni.github.io/Talent-intelligence-dashboard/)

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Clinical Recruitment Scope and Pool Distribution](#2-clinical-recruitment-scope-and-pool-distribution)
3. [Key Performance Indicators Overview](#3-key-performance-indicators-overview)
4. [System Architecture and Data Flow](#4-system-architecture-and-data-flow)
5. [Core Analytics Matrix (6 Synchronized Cards)](#5-core-analytics-matrix-6-synchronized-cards)
6. [Executive Strategic Suite (8 Intelligence Modules)](#6-executive-strategic-suite-8-intelligence-modules)
7. [Candidate Directory, 360-Degree Dossier, Importer, and AI Assistant](#7-candidate-directory-360-degree-dossier-importer-and-ai-assistant)
8. [Design System and Theme Tokens](#8-design-system-and-theme-tokens)
9. [Project Directory Structure](#9-project-directory-structure)
10. [Running Locally and Rebuilding Bundles](#10-running-locally-and-rebuilding-bundles)
11. [GitHub Pages Deployment and Documentation Links](#11-github-pages-deployment-and-documentation-links)

---

## 1. Executive Summary

The **Talent Intelligence Executive Command Center (`Ri8Fit`)** is a zero-backend client-side single-page application (SPA) built for **Clinical Data Management (CDM)** recruitment operations across CROs, biotech firms, and pharmaceutical sponsors.

During the **`15-Jul-2026` to `15-Sep-2026` (`62`-calendar-day)** hiring campaign, Ri8Fit tracks **122 verified candidates** across **9 specialized clinical roles** and **4 functional streams**, connecting sourcing funnel conversion, client evaluation telemetry, compensation ROI, offer reneging risk, and cohort onboarding readiness.

> In clinical trials, Electronic Data Capture (EDC) database builds and validation must complete prior to **First-Patient-In (FPI)**. Ri8Fit gives talent acquisition and clinical operations leaders real-time visibility into role fulfillment, notice-period buyout ROI, and Day-1 readiness.

---

## 2. Clinical Recruitment Scope and Pool Distribution

The active dataset (`data.js` / `data.json`) spans **122 candidates** across **9 specialized roles** grouped into **4 functional domains** (`Data Management`: 63, `Clinical Programming`: 38, `Quality & UAT`: 19, `Medical Coding`: 2):

```mermaid
pie title Candidate Distribution Across 9 Clinical Roles (122 Total)
    "RAVE Programmer (27)" : 27
    "Data Reviewer (23)" : 23
    "UAT Tester (19)" : 19
    "Lab Data Manager (16)" : 16
    "Vendor Data Manager (13)" : 13
    "External Data Manager (11)" : 11
    "Report Programmer (8)" : 8
    "Clinical Programmer (3)" : 3
    "Medical Coder (2)" : 2
```

### Role Requisition Alignment Summary

| # | Specialist Role | Functional Domain | Target | Pool | L1 Screened | Offers + Shortlist | Fulfill % | Campaign Runway |
| :-: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| 1 | RAVE Programmer | Clinical Programming | 6 | 27 | 15 | 6 | 100% | Extended `30-Sep` (+15D) |
| 2 | Data Reviewer | Data Management | 7 | 23 | 8 | 7 | 100% | `15-Sep` (On Time) |
| 3 | UAT Tester | Quality & UAT | 5 | 19 | 6 | 3 | 60% | `15-Sep` (On Time) |
| 4 | Lab Data Manager | Data Management | 3 | 16 | 6 | 3 | 100% | Extended `30-Sep` (+15D) |
| 5 | Vendor Data Manager | Data Management | 3 | 13 | 3 | 2 | 67% | `15-Sep` (On Time) |
| 6 | External Data Manager | Data Management | 3 | 11 | 2 | 1 | 33% | `15-Sep` (On Time) |
| 7 | Report Programmer | Clinical Programming | 2 | 8 | 7 | 1 | 50% | Extended `30-Sep` (+15D) |
| 8 | Clinical Programmer | Clinical Programming | 2 | 3 | 2 | 1 | 50% | `15-Sep` (On Time) |
| 9 | Medical Coder | Medical Coding | 2 | 2 | 2 | 2 | 100% | `15-Sep` (On Time) |
| **Σ** | **Total Summary** | **4 Functional Streams** | **33** | **122** | **51** | **26** | **79%** | **62-Day Horizon** |

---

## 3. Key Performance Indicators Overview

| Metric | Live Value | Operational Definition |
| :--- | :---: | :--- |
| **Total Pool** | **122** | Total verified profiles indexed in `data.js` |
| **L1 Interviewed** | **51 (41.8%)** | Candidates with a recorded L1 technical screening date |
| **L2 Completed** | **29 (23.8%)** | Candidates marked `Completed` in L2 client evaluation |
| **Offered (Released)** | **20 (16.4%)** | Confirmed formal offers released (`26` total including shortlisted) |
| **Offer Shortlisted** | **5 Active** | Cleared candidates queued for offer release (`+1` historical Candidate No Show) |
| **Onboarded** | **4** | Employees actively deployed (`03-Aug-2026` cohort) |
| **Yet to Onboard (YTO)** | **16** | Accepted offers across Sep 1 (`11`), Oct 1 (`1`), and Nov 1 (`4`) cohorts |
| **Interview Rejection** | **16** | Candidates rejected/dropped following an L1 interview |
| **Candidate Rejection** | **5** | Profiles screened out prior to L1 interview |
| **Committed Payroll** | **₹2.43 Cr** | Cumulative annual offered CTC across 20 positive offers (`₹2,43,14,000`) |
| **Avg Offered CTC** | **₹12.16 LPA** | Displayed as `₹12.2 LPA` on KPI card (`₹7.70 LPA` to `₹27.00 LPA` range) |
| **Agency Fees Avoided** | **₹20.25 Lakhs** | Direct-sourcing cost avoidance at `8.33%` external search fee |

---

## 4. System Architecture and Data Flow

```mermaid
flowchart TD
    subgraph DataLayer ["Data and Ingestion Layer"]
        A["data.js (122 Candidate Records)"] --> B["normalizeRecord()"]
        X["SheetJS Upload or Clipboard Paste"] --> B
        B --> C["masterData and Global Filter State"]
    end

    subgraph AnalyticsLayer ["Analytics and Modal Engine (app.js)"]
        C --> D["updateKPIs() (9 Scorecards)"]
        C --> E["6 Core Analytics Cards + Studio Mode"]
        C --> F["8 Executive Strategic Modals"]
        C --> G["Candidate Directory and 360 Dossier"]
        C --> H["Ri8Fit AI Assistant (14 Intents)"]
    end

    subgraph BuildDeploy ["Build and Delivery Pipeline"]
        SRC["index_source.html + styles.css + app.js + data.js"] --> BLD["build_standalone.js"]
        BLD --> OUT["index.html and index_standalone.html"]
        OUT --> GHA["GitHub Actions (deploy.yml)"]
        GHA --> WEB["GitHub Pages Live Site"]
    end
```

---

## 5. Core Analytics Matrix (6 Synchronized Cards)

The **`Analytics Matrix`** view renders 6 synchronized cards, each supporting **Interactive Studio Maximize Mode** (`openStudioModal`) with independent role filtering:

1. **Recruitment Funnel & Conversion (`#cardFunnel`):** Custom 5-tier SVG funnel (`122 → 51 → 29 → 26 → 20`, `16.4%` end-to-end).
2. **Candidates by Status (`#cardStatus`):** Horizontal Chart.js bar chart across 8 buckets (`Sourced Pool: 66`, `Offered: 20`, `Interview Rejection: 16`, `Waiting Feedback: 6`, `Candidate Rejection: 5`, `Offer Shortlisted: 5`, `No Show: 3`, `L1/L2 Active Pipeline: 1`).
3. **Role Requisition Alignment (`#cardFunction`):** Interactive sticky-header/footer summary table comparing `ROLE_TARGETS` (`33`) against Pool (`122`), L1 (`51`), Offers+Shortlist (`26`), and Fulfillment %.
4. **Candidates by Role (`#cardRole`):** Ranked horizontal Chart.js bar chart across all 9 clinical roles.
5. **Offer & Onboarding Breakdown (`#cardOnboard`):** Vertical Chart.js bar chart with in-card segment filters (`All Stages`, `Offers`, `Joined`, `YTO`, `Rejected`).
6. **Role Campaign Timelines (`#cardTrend`):** 62-day runway (`15-Jul` to `15-Sep-2026`) tracking milestone gates and flagging `+15D Overrun` roles (`RAVE Programmer`, `Lab Data Manager`, `Report Programmer`).

---

## 6. Executive Strategic Suite (8 Intelligence Modules)

Located above the KPI strip (`#execToolsBar`):

1. **Notice Period & Fast Joiners (`#btnNoticeRadar`):** Availability breakdown (`≤15 Days: 18`, `30 Days: 45`, `60 Days: 38`, `90 Days: 21`; `51.6%` fast-track `≤30d`).
2. **Offer Risk & Retention Radar (`#btnOfferRiskRadar`):** Retention confidence scoring across all `26` offers & shortlists (`85%` cohort confidence: `21` Low Risk, `1` Moderate Watchlist, `4` Elevated Risk) plus an interactive **Notice Buyout ROI Simulator** (`₹85,000`/candidate accelerating joining by `+16` days and preserving `₹24.0L`/candidate = `28.2x ROI`).
3. **15-Sep Goals & Closure (`#btnTimeToFill`):** Requisition closure forecast toward the `15-Sep-2026` target (`12-Sep-2026` projected finish).
4. **Interview Speed & SLA (`#btnSlaRadar`):** `94.2%` SVG velocity gauge, 4 stage TAT benchmarks (`4.2d`, `5.8d`, `3.1d`, `28.4d`), and 9-role turnaround table.
5. **Client Feedback Analytics (`#btnInterviewAnalytics`):** Evaluation breakdown across Confirmed, Shortlisted, Waiting Feedback, and Rejected candidates, with 1-click **Generate Offer Letter** memo printing.
6. **Talent Pool & Roles (`#btnTalentTelemetry`):** Role-by-role pool share % and 4 functional stream totals.
7. **Compensation & Savings (`#btnBudgetOptimizer`):** Committed payroll (`₹2.43 Cr`), `8.33%` agency fee avoidance (`₹20.25 Lakhs`), per-candidate CTC/hike/fee-savings inspector, and role min/avg/max salary bands.
8. **Cohort Onboarding Tracker (`#btnOnboardingFlightDeck`):** Day-1 operational readiness (`96.4%` overall: IT Laptops `94%`, BGV `100%`, EDC Access `90%`) with interactive cohort filter cards (`All`, `Joined 03-Aug`, `Sep 1`, `Oct 1`, `Nov 1`).

Additional built-in modals include **Compensation & CTC Intelligence** (`#ctcModalOverlay`), **C-Suite Briefing Deck PDF** (`#executiveReportModal`), **Offer Brief & Email Drafter** (`#offerBriefModal`), **Geography & Hub Heatmap** (`#geoHubsModal`), **EDC Skill Matrix** (`#skillMatrixModal`), and **Seniority Matrix** (`#seniorityMatrixModal`).

---

## 7. Candidate Directory, 360-Degree Dossier, Importer, and AI Assistant

- **Verified Candidate Registry (`Candidate Directory` Tab):** Searchable 122-row, 12-column table filtering instantly across 10 candidate fields (`name`, `role`, `status`, `clientFeedback`, `function`, `domain`, `onboard`, `interviewDate`, `presentCtcRaw`, `offeredCtcRaw`).
- **360° Candidate Dossier (`openDossierModal`):** Clicking any candidate row opens their 5-step milestone stepper (`Sourced → L1 → L2 → Offer → Onboarded`), CTC hike summary, and clipboard brief export.
- **Live Excel / CSV Importer (`#dataSyncBtn`):** Powered by SheetJS (`XLSX`); accepts `.xlsx`, `.xls`, `.csv`, `.tsv`, `.json` uploads or pasted spreadsheet rows (`Replace` / `Append` modes) and provides a downloadable `CDM_Candidate_Import_Template.csv`.
- **Exports:** Master CSV export (`#exportCsvBtn`) and printable A4 C-Suite PDF Report (`#printBtn`).
- **Ri8Fit AI Assistant (`#btnAiChatbotTrigger`):** Floating consultative assistant with 7 suggestion chips and 14 rule-based intent handlers supporting `#sno`/name candidate lookups, campaign summaries, role breakdowns, notice buyouts, compensation ROI, and Ri8Fit Match Score weights (`35%` EDC, `25%` Regulatory, `15%` Seniority, `15%` Availability, `10%` CTC).

---

## 8. Design System and Theme Tokens

Implemented in [`styles.css`](styles.css) with an instant toggle (`#themeToggleBtn`) persisted in `localStorage` (`cdm_theme`):

| CSS Custom Property | Light Theme (`data-theme="light"`, Default) | Dark Theme (`data-theme="dark"`) |
| :--- | :--- | :--- |
| `--bg-app` | `#f8fafc` | `#001122` |
| `--bg-card` | `#ffffff` | `#01162b` |
| `--bg-surface` | `#f1f5f9` | `#011224` |
| `--border` | `#e2e8f0` | `rgba(0, 229, 255, 0.08)` |
| `--border-focus` | `#2563eb` | `#00e5ff` |
| `--text-primary` | `#0f172a` | `#f8fafc` |
| `--text-secondary` | `#334155` | `#cbd5e1` |
| `--text-muted` | `#64748b` | `#8fa0b5` |

---

## 9. Project Directory Structure

```text
Talent-intelligence-dashboard/
├── .github/workflows/deploy.yml       # GitHub Actions CI/CD Pages pipeline
├── .gitignore                         # Git ignore rules
├── .nojekyll                          # Disables Jekyll processing on GitHub Pages
├── index_source.html                  # Primary HTML source template
├── index.html                         # Compiled modular entrypoint (served on Pages)
├── index_standalone.html              # Portable single-HTML bundle (inlined CSS/JS/logos)
├── styles.css                         # Unified responsive design system & themes
├── app.js                             # Analytics engine, charts, modals, importer, AI bot
├── data.js                            # 122-candidate dataset (recruitmentData array)
├── data.json                          # JSON representation of the 122-candidate dataset
├── chart.min.js                       # Local Chart.js library copy
├── lucide.min.js                      # Local Lucide Icons library copy
├── logo-dark.png                      # Brand logo for dark theme
├── logo-light.png                     # Brand logo for light theme
├── logo.png                           # Standard brand logo asset
├── build_standalone.js                # Node.js compiler generating index.html & standalone
├── server.js                          # Local Node.js static server (port 8085)
├── documentation.html                 # Interactive Markdown + Mermaid documentation viewer
├── DOCUMENTATION.md                   # Complete technical & functional documentation
├── LEADERSHIP_SUBMISSION_DOCUMENT.md  # Leadership submission package (Markdown)
├── LEADERSHIP_SUBMISSION_DOCUMENT.html# Self-contained printable HTML/PDF leadership report
├── parse_data.py                      # Raw dataset parser utility (Python)
├── parse_all_raw.js                   # Raw dataset parser utility (Node.js)
├── check_raw.js                       # Raw dataset verification helper
├── push_to_github.ps1                 # PowerShell Git push helper
└── README.md                          # Project README
```

---

## 10. Running Locally and Rebuilding Bundles

### Option 1: Open Live Deployment (Recommended)
Visit **https://narasimhamachineni.github.io/Talent-intelligence-dashboard/** in any modern browser.

### Option 2: Open Portable Standalone Bundle Directly
Double-click [`index_standalone.html`](index_standalone.html) in Chrome, Edge, Firefox, or Safari (requires internet access only for CDN libraries/fonts).

### Option 3: Local Node.js Server
```bash
node server.js
# Open http://localhost:8085/
```
*(Configure custom port with `PORT=8090 node server.js`.)*

### Option 4: Local Windows PowerShell Server (No Node.js Required)
Run directly inside the project directory:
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

### Option 5: Python HTTP Server (If Python 3 Is Installed)
```bash
python -m http.server 8085
# Open http://localhost:8085/
```

### Recompiling Production HTML Bundles
After modifying [`index_source.html`](index_source.html), [`styles.css`](styles.css), [`app.js`](app.js), or [`data.js`](data.js):
```bash
node build_standalone.js
```

---

## 11. GitHub Pages Deployment and Documentation Links

This repository deploys automatically via [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) on every push to `main`:

- **Live Production Dashboard:** https://narasimhamachineni.github.io/Talent-intelligence-dashboard/
- **Standalone Bundle:** https://narasimhamachineni.github.io/Talent-intelligence-dashboard/index_standalone.html
- **Printable Leadership Submission Report:** https://narasimhamachineni.github.io/Talent-intelligence-dashboard/LEADERSHIP_SUBMISSION_DOCUMENT.html
- **Technical Documentation:** [`DOCUMENTATION.md`](DOCUMENTATION.md)
- **Leadership Submission Markdown:** [`LEADERSHIP_SUBMISSION_DOCUMENT.md`](LEADERSHIP_SUBMISSION_DOCUMENT.md)
- **GitHub Source Repository:** https://github.com/NarasimhaMachineni/Talent-intelligence-dashboard
