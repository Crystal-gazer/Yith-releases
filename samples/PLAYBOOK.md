# Yith Sample Research Corpus & Analyst Playbook (v0.3.0)

Yith launches with a **completely clean, empty workspace** (zero preloaded mock data). This `samples/` directory provides a self-contained 5-document institutional equity research dataset so you can test every feature end-to-end in under 5 minutes—either in **No-AI (Deterministic)** mode or with a **Local GGUF LLM** sidecar.

---

## Included Sample Corpus (`samples/`)

| File | Issuer | Form / Period | Key Forensic Signals Embedded |
| :--- | :--- | :--- | :--- |
| `KSTL_10K_FY2024.txt` | Kestrel AI Systems Inc. (`KSTL`) | 10-K · `FY2024` | Baseline 38% top-3 concentration, 18–24 wk CoWoS-S, 12-mo inventory reserve (`4.6%`), 3-yr ASC 985-20 software life, `3.25x` leverage covenant, `14.1%` GAAP Op margin |
| `KSTL_10K_FY2025.html` | Kestrel AI Systems Inc. (`KSTL`) | 10-K · `FY2025` | Customer A jumps to `33%` rev / `44%` AR with `30-day` termination for convenience, CoWoS-L `34–42 wk` + `$280.0M` prepayment, `$96.0M` BIS export hold, 18-mo reserve extension (`+$16.4M`), 5-yr software life (`+$21.5M`), leverage covenant relaxed `3.75x`, **Item 8 HTML reconciliation table** |
| `KSTL_Q1_FY2026_Transcript.json` | Kestrel AI Systems Inc. (`KSTL`) | Transcript · `Q1 FY2026` | Constructive quarter: Revenue beat/raise (`$1,540.0M`), GM `+140 bps`, direct CFO quantification of `36.0%` Customer A share & `700 bps` ASIC margin spread |
| `KSTL_Q2_FY2026_Transcript.json` | Kestrel AI Systems Inc. (`KSTL`) | Transcript · `Q2 FY2026` | **Defensive shift**: FY2026 FCF trimmed (`$920.0M → $760.0M`), Revenue guidance trimmed, Analyst-driven **Non-Responsive (9/10)** CEO deflection on 3nm tape-out slip, DIO surge Q&A, plus **Management-driven** IR portal prompt |
| `GRDV_Q2_FY2026_Transcript.json` | GridVault Energy Systems Inc. (`GRDV`) | Transcript · `Q2 FY2026` | Contrasting constructive issuer: Revenue & GM beat, FY2026 FCF raised (`$235.0M → $265.0M`), direct `$18.0M` slippage disclosure (`1–2/10` evasion) |

---

## Step-by-Step Analyst Walkthrough

### Preflight: Verify Clean Startup & Select Engine Mode
1. Launch Yith. Confirm the left **Research Corpus** sidebar shows `No Filings Indexed Yet` (`0` indexed documents) and the right **Provenance & Audit Inspector** shows `No Citations Selected`.
2. Choose your inference mode:
   - **Fastest / Zero-Setup (`No-AI Deterministic`):** Press **`Cmd/Ctrl + Shift + N`** (or click `Local LLM · Active` in the sidebar) to toggle **`No-AI · Deterministic`** (`0 MB` model RAM, instant BM25 + Myers diff + forensic rule engine).
   - **Local LLM Sidecar (Desktop):** Click **`Local AI & GGUF Models -> Setup`** in the sidebar to download or import an Apache-2.0 / MIT `.gguf` model and launch the built-in `llama-server` on `http://127.0.0.1:8080`.

---

### Step 1: Batch-Ingest the Sample Files (`Cmd/Ctrl + I`)
1. Press **`Cmd/Ctrl + I`** (or click **Ingest Filing**) to open the **Batch Filing & Transcript Ingestion Queue**.
2. Click **Browse Files** (or drag and drop all 5 files from `samples/`) to queue:
   - `KSTL_10K_FY2024.txt`
   - `KSTL_10K_FY2025.html`
   - `KSTL_Q1_FY2026_Transcript.json`
   - `KSTL_Q2_FY2026_Transcript.json`
   - `GRDV_Q2_FY2026_Transcript.json`
3. Verify Yith auto-tags `Ticker` (`KSTL` / `GRDV`), `Doc Type` (`10-K` / `TRANSCRIPT`), and `Period Label` (`FY2024`, `FY2025`, `Q1 FY2026`, `Q2 FY2026`) from each filename—while reading issuer names automatically from the file headers/JSON.
4. Click **Start Sequential Batch (5)**. Wait for all 5 rows to show green `Indexed`, then close the modal (or note it lands cleanly in **Document Reader**).
5. In the **Research Corpus** sidebar, test the **`Ticker` / `Date` / `Type`** sort toggles and note the checkboxes controlling which documents appear as rows in Matrix Grid.

---

### Step 2: Global Semantic Search Across All Issuers
1. Click the **`Global Semantic Search...`** input at the top of the left **Research Corpus** sidebar.
2. Search **`hyperscaler termination`**:
   - Observe top hit pointing to `KSTL · FY2025 · Item 1A` (`Customer A` 30-day termination for convenience).
3. Search **`substation transformer`**:
   - Observe top hit switching to `GRDV · Q2 FY2026 · ANALYST_QA_1`.
4. Click any hit to jump straight to that section in **Document Reader** and populate the **Provenance Inspector**. Click **Reset** to restore the corpus tree.

---

### Step 3: Cross-Document Matrix Grid (`1`)
1. Press **`1`** to open **Matrix Grid**. You should see all 5 ingested documents across the 4 default columns (`Customer Concentration`, `Margin & Non-GAAP Bridge`, `Accounting Policy & Reserves`, `CapEx & Leverage`).
2. Add a custom column:
   - **Column title:** `Export Controls`
   - **Question:** `What BIS export control backlog holds or restricted revenue percentages were disclosed?`
   - Click **Add Column** and watch Yith synthesize the new column across all 5 checked rows.
3. Click **`All Cells`** -> **`Showing Flagged Anomalies`** to isolate flagged disclosures (e.g., termination clauses, CoWoS delays, FCF guidance trims, write-offs). Toggle back to **`All Cells`**.
4. Click the `KSTL · FY2025` cell under **Accounting Policy & Reserves**:
   - Inspect the exact quote and confidence in the right **Provenance & Audit Inspector**.
   - Click **`Flag` / `Flagged`** in the Inspector header and confirm the amber badge updates in the Matrix cell and persists across view switches.
5. Click **`Export CSV`** to generate a formula-sanitized spreadsheet export (`=`, `+`, `-`, `@` prefixed safely while preserving negative financial percentages).

---

### Step 4: Forensic Redline Diff (`2`)
1. Press **`2`** to open **Forensic Redline Diff**. Ensure `KSTL` is active with **Prior:** `FY2024 · 10-K` and **Current:** `FY2025 · 10-K`.
2. Notice the severity badges computed by `shared/forensic_rules.json`:
   - **`Item 1A` (`Risk Factor Shift` · `HIGH`)**: flags `33%` Customer A concentration, `30 days` termination for convenience, `$280.0M` CoWoS-L prepayments, and `$96.0M` BIS licensing hold.
   - **`Item 7` (`Accounting Policy` · `HIGH`)**: flags `12 -> 18 months` inventory reserve horizon (`+$16.4M` COGS benefit) and `3 -> 5 years` ASC 985-20 useful life change (`+$21.5M` R&D benefit), plus covenant relaxation `3.25x -> 3.75x`.
   - **`Item 8` (`Non-GAAP Bridge` · `HIGH`)**: flags GAAP operating margin `-280 bps` while Non-GAAP adjustments expanded via `$88.0M` foundry ramp-yield write-offs.
3. Toggle **`Section-only (Item 1A)`** and **`Showing Changed Lines Only`** to isolate redline Risk Factor additions (`+`) and deletions (`-`).
4. Click **Inspect Provenance** on `Item 7`, then export a **JSON / TXT / PDF** provenance brief from the right Inspector.

---

### Step 5: Guidance Ledger, Tone Timeline & Q&A Evasion Audit (`3`)
1. Press **`3`** to open **Guidance & Q&A Ledger**.
2. Inspect the D3 **Management Sentiment & Tone Timeline (`KSTL`)**:
   - Track KSTL moving from `FY2024` / `Q1 FY2026` constructive beats into a **Defensive** regime drop in **`Q2 FY2026`** (lower sentiment, spiked evasion index, elevated hedging %).
   - Hover and click timeline nodes (or quarterly cards below the SVG) to inspect verbatim tone quotes in Provenance Inspector.
   - Switch scope from **`KSTL Only`** to **`All Coverage`** and use the chart's ticker dropdown (`KSTL` <-> `GRDV`) to contrast Kestrel's defensive Q2 shift against GridVault's constructive raise.
3. Review **Forward Guidance & Actuals Ledger**:
   - Spot KSTL `Q1 FY2026` `BEAT` / `RAISED` rows turning into `Q2 FY2026` `TRIMMED` rows (`Free Cash Flow`: `$920.0M -> $760.0M`, `Revenue`: `$6,450.0M -> $6,280.0M`).
   - Navigate a row with keyboard **`Tab` + `Enter`** and toggle **`Flag`** in Provenance Inspector.
4. Filter **Analyst Q&A Evasion & Tone Drift Audit**:
   - Click **`Analyst-driven`** vs. **`Management-driven`** to separate Priya Nair's **9/10 `Non-Responsive`** 3nm tape-out question from the pre-submitted `IR Shareholder Portal` prompt.
   - Set **Min Q&A Evasion Filter** to **`High Evasion Only (7+)`** to surface only high-evasion deflections.

---

### Step 6: Document Reader & Extracted HTML Table Verification (`4`)
1. Select **`KSTL · FY2025 (10-K)`** from the left **Research Corpus** sidebar (or press **`4`** and jump from Provenance Inspector with **`R`**).
2. Scroll to **Item 8** to verify the parsed **GAAP-to-Non-GAAP Reconciliation HTML Table** rendered inline inside Document Reader.
3. Press **`Cmd/Ctrl + F`**, type `ASC 985-20`, press **`Enter`** to step matches, and verify normalized quote highlighting when jumping back via **`R`** from any Provenance target.

---

### Step 7: Runtime Telemetry & Local Storage Verification (`Cmd/Ctrl + .`)
1. Press **`Cmd/Ctrl + .`** to open the **Runtime & Security Drawer**.
2. Review indexed document/chunk telemetry, loopback-only network guard (`127.0.0.1` / `localhost` / `[::1]`), and **Flush WAL Checkpoint** (live SQLite WAL checkpoint in Desktop Tauri builds).
3. Press **`Cmd/Ctrl + /`** anytime to inspect all 14 keyboard shortcuts.
