# P03 — StockBridge: purchase proposals and stock review (team version)
Members: Gabriel George Youssef Mikhail (A8HSG9), Posta Barnabás ([student ID not provided])
Course: Data-driven Application Development, MSc Data Science, University of Debrecen.
Instructor: Marcell Beregi-Kovács (confirmed: a two-person group solves the **team** version; there is no demo).


## Status of the parts

| Part | Owner | Status |
|---|---|---|
| Validation, API client, SQLite, SQL reports Q1–Q5 | Member 1 | done, tested, real runs OK |
| Gemini extraction + dev-set evaluation | Member 1 | done; real run: 60/60 ok, dev accuracy 10/10 on all fields |
| Rules R1–R5, flags, cases | Member 1 | done, tested, real numbers in section 4 |
| Review import, precision per rule, R3 tuning (code) | Member 1 | done, tested with fakes; **real review data: not supplied; run the joint case review and import the exported CSV** |
| Run-report sender for flow F1 (`--send-report`) | Member 1 | done, tested with fakes; **real flow: not verified from supplied evidence; run against the configured F1 endpoint** |
| Extension X4 data-quality report, X6 CI | Member 1 | code done; **evidence: not supplied; attach the generated report screenshot and CI run links** (see section 9) |
| SharePoint list, Power Apps app, flows F1/F2/F3 | Member 2 (Posta Barnabás) | app (3 screens), F1 and F2 built; F3 and screenshots: **Not supplied / not yet evidenced** — see `powerplatform/SPEC.md` |
| Review of every case, README sections 7–8, `CONTRIBUTIONS.md` | both | pending: complete joint case review and finish README sections 7–8 plus `CONTRIBUTIONS.md` |

## 1. Architecture

```text
data/*.csv ─► validate ─► Frankfurter API (cache) ─► order value in HUF ─┐
     │                                                                   ▼
     │                         Gemini (cache) ─► extractions ─► rules R1–R5 ─► flags.csv ─► cases.csv
     ▼                                                                   │                      │
rejected_rows.csv                       SQLite project.sqlite ◄──────────┘                      │
                                              │                                                  ▼
                              SQL reports Q1–Q5, PRECISION            SharePoint list ─► Power Apps app ─► F2 approval flow
                                                                       (Member 2)
run report (JSON) ──HTTP──► F1 flow ──► Excel table tblProjectRuns + receipt        (--send-report)

Team loop: export list ─► --import-reviews ─► reviews.csv ─► precision per rule ─► tuned R3 ─► output/tuned/
```

## 2. Setup

- Python 3.11 or newer (developed on 3.10–3.13).
- ```
  python -m venv .venv
  .venv\Scripts\activate           # macOS/Linux: source .venv/bin/activate
  python -m pip install -r requirements.txt
  ```
- Environment variables (names only, never values, never in Git):
  `GEMINI_API_KEY` (Gemini), `GEMINI_MODEL` (optional model name), `FLOW_URL` (HTTP URL of flow F1).
- Check the Gemini setup: `python check_gemini.py` (one small request; never prints the key).
- Power Platform (Member 2): SharePoint list `P03 Review Queue`; canvas app `P03 Review Queue`; flows F1 (run report), F2 (`F2_Approval`), F3 (planned; implementation not confirmed).

## 3. Commands

| Purpose | Command |
|---|---|
| Full local pipeline | `python main.py --scope team` |
| Tests (241) | `pytest` |
| Lint | `ruff check .` |
| Send the run report (F1) | `python main.py --scope team --send-report` |
| Send the same report again (flow must answer `duplicate`) | `python main.py --scope team --resend-last-report` |
| Import the review decisions (exported list) | `python main.py --scope team --import-reviews <exported file>` |
| Run with the tuned R3 threshold → `output/tuned/` | `python main.py --scope team --r3-tolerance <days>` |
| Data-quality report (X4) | `python main.py --scope team --data-quality` |
| Gemini model / pause between calls | `--model <name>`, `--gemini-pause <seconds>` |

Deleting `output/api_cache/` forces fresh API calls; deleting `output/llm_cache.json` forces fresh Gemini calls.
A normal run never sends anything to the flow. The default threshold of R3 is the brief's rule (tolerance 0).

## 4. Results of the final run

Real values so far (team file):
- Rows / accepted / rejected: 66 / 60 / 6 (MISSING_ID, DUPLICATE_ID, UNKNOWN_REFERENCE, INVALID_DATE, 2 × INVALID_VALUE).
- Exchange rates: 45 (currency, date) pairs; the rerun made 0 calls. 15 non-HUF orders use an earlier `RateDate` (weekends).
- Gemini: 60 ok, 0 failed. Q3 (R3 in SQL): 11 proposals.
- Flags per rule and cases (High / Medium): `flags per rule: R1=14  R2=13  R3=11  R4=6  R5=8   cases=39 (High 24, Medium 15)`.
- Tests: 241 passed. Gemini dev-set accuracy: 10/10 on `delay_days`, `partial_delivery` and `price_increase_pct`.

## 5. Database schema

```mermaid
erDiagram
    products  ||--o{ purchases : "ProductID"
    suppliers ||--o{ purchases : "SupplierID"
    purchases ||--|| order_values : "PurchaseID"
    purchases ||--|| extractions : "PurchaseID = RecordID"
    purchases ||--o{ flags : "PurchaseID = RecordID"
    purchases ||--o| cases : "PurchaseID = CaseID"
    cases ||--o| reviews : "CaseID"
    cases ||--o{ review_codes : "CaseID"
    products  { text ProductID PK  text ProductName  text Category  int TargetStock  int MaxOrderHUF }
    suppliers { text SupplierID PK  text SupplierName  text Country  text PreferredCurrency  int LeadDays }
    purchases { text PurchaseID PK  text ProductID FK  text SupplierID FK  text OrderDate  int Quantity  real UnitPrice  text Currency  int StockOnHand  int WeeklyDemand  text SupplierMessage }
    api_rates { text Currency PK  text RequestDate PK  text RateDate  real RateToHUF }
    order_values { text PurchaseID PK_FK  int OrderValueHUF }
    extractions { text RecordID PK_FK  int delay_days  text partial_delivery  real price_increase_pct  text ExtractionStatus }
    flags { text RecordID PK_FK  text RuleID PK  text ReasonCode  text Severity  real RiskScore }
    cases { text CaseID PK_FK  text Severity  real RiskScore  text ReasonCodes  text Status  text ProductName  text SupplierName  text Currency  int OrderValueHUF  int delay_days }
    reviews { text CaseID PK_FK  text ReviewDecision  text ConfirmedCodes  text ReviewerNotes }
    review_codes { text CaseID PK_FK  text ReasonCode PK }
```

`api_rates` is joined to `purchases` on (Currency, OrderDate = RequestDate) with a LEFT JOIN; HUF has no rows (rate 1).
The database is rebuilt from scratch in every run (no duplicates after a rerun).

## 6. Gemini extraction

- Model: `gemini-3.1-flash-lite` (default; `--model` to change). Key from `GEMINI_API_KEY`.
- Input: `SupplierMessage` of every accepted record. Output: `delay_days` (integer, weeks → days), `partial_delivery`
  (boolean), `price_increase_pct` (number).
- Structured output: the JSON schema is sent with every request (`response_mime_type="application/json"`,
  `response_json_schema`), temperature 0; every answer is validated with a strict Pydantic model.
- An invalid answer is retried once; an API error (429, 5xx, network) is retried at most three times with a pause
  (5, 15, 30 s); otherwise `ExtractionStatus = failed` and the Gemini rules (R2, R5) skip the record. A wrong key or
  an unknown model (HTTP 400/401/403/404) stops the run with a message.
- Cache `output/llm_cache.json` (key = prompt version + model + text). Results: table `extractions` and `output/extractions.csv`.
- The prompt contains three examples written by us; none comes from `llm_dev_set.csv`.
- **Accuracy on `data/llm_dev_set.csv`** (`output/llm_dev_eval.csv`): `delay_days` 10/10, `partial_delivery` 10/10,
  `price_increase_pct` 10/10 (100 % each; the goal was 80 %). No prompt changes were needed after the first version.
- Check on the real data: all 60 extractions were compared with the message texts (templated sentences) by an
  independent script: 0 differences. 70 requests were needed for 61 distinct texts; the 9 extra were retries.
- Limitation: the dev texts and the real messages share the same style, so 100 % on 10 texts does not prove 100 % on new styles.

## 7. App and flows

### SharePoint list
List `P03 Review Queue`, created from `output/cases.csv` (column types per `powerplatform/SPEC.md`: Severity and Status Choice,
RiskScore / OrderValueHUF / delay_days Number, CaseID in Title, ReasonCodes single line of text).
Review columns added: ReviewDecision (Choice), ReviewerNotes (multi-line), ResolvedDate (Date), ApprovalStatus (single line),
ApprovalComment (multi-line), ApprovalDate (Date and time), ConfirmedCodes (single line).

### Canvas app
Blank canvas app (`P03 Review Queue`), three screens:
- **Browse:** vertical gallery of the list, sorted by RiskScore descending; SearchBox (CaseID prefix search, `Default = ""`);
  Severity and Status dropdown filters with a "Mind" (all) option; Dashboard button.
- **Review:** case context labels (CaseID, Severity, Status, RiskScore, ProductName, ReasonCodes); `DecisionDropdown`
  (Confirmed / FalsePositive / NeedsMoreInfo); `NotesInput` (multiline); `CodesCombo` (Combo box, `Split(ReasonCodes; ";")`,
  multiple selection); **Start review** button (sets `Status = InReview`); **Resolve/Save** button with gating:
  needs notes, decision ≠ NeedsMoreInfo, Confirmed needs ≥1 code, FalsePositive needs 0 codes, and a High case needs
  `ApprovalStatus = Approved`; `Patch` + success `Notify` + `Navigate` back to Browse; `Refresh` on Browse `OnVisible`.
- **Dashboard:** three counts — total cases, High cases, Resolved cases.
- **Approval section (Review screen):** shows `ApprovalStatus`, **Refresh** button, **Request approval** button calling flow F2.
- Screenshots: not supplied (expected files: `powerplatform/app_browse.png`, `powerplatform/app_review.png`, `powerplatform/app_dashboard.png`).

### Flows
- **F1 run report:** trigger **When an HTTP request is received** (schema generated from the Python payload); action
  **Add a row into a table** (Excel Online, `project_runs.xlsx`, table `tblProjectRuns`) with `RunID`, `ProjectID`, `Scope`,
  `ReceivedAt` (Budapest time, `yyyy-MM-dd HH:mm:ss`), the five counts and `Alert`; then **Response** 200 with
  `{"run_id": ..., "status": "recorded", "alert": true/false}`. Screenshot: not supplied (flow URL intentionally remains hidden).
  - Tested with `python main.py --scope team --send-report` (and `--resend-last-report` for duplicate).
  - Note: because the SharePoint list lives in the personal OneDrive (`-my.sharepoint.com`), the SharePoint write-back was
    deferred; approval/notification steps use email instead.
- **F2 approval:** Power Apps trigger (V2), input = list item; **Start and wait for an approval** (Approve/Reject – First to
  respond) to the university address; Condition on `Outcome` = `Approve` → (write `Approved` / email); else rejected.
  Called from the app's **Request approval** button (`F2_Approval.Run()`). Screenshot: not supplied.
- **F3 own flow (implementation pending):** Planned design: create a Planner task for every Confirmed case. Use a SharePoint **item created or modified** trigger with a
  trigger condition (new feature not covered in class). Document purpose, trigger, steps, new feature, screenshot.

## 8. Feedback loop
How it works (code is done; real review data has not been supplied, so no measured feedback-loop results are claimed):
1. Both members review **every** case in the app by the guideline of `P03_stockbridge/BRIEF.md` section 10
   (about a third each): `ReviewDecision`, `ConfirmedCodes`, `ReviewerNotes`.
2. Export the list (Lists → Export → Export to CSV) and run
   `python main.py --scope team --import-reviews <file>`. Problems are printed (unknown CaseID, no decision, code not in the
   case, decision that does not fit the codes). `output/reviews.csv` is written; tables `reviews` and `review_codes` are loaded
   in every later run (a review of a case that no longer exists is skipped with a warning).
3. `output/rule_precision.csv` comes from the `-- PRECISION` query in `sql/queries.sql`.
4. The run prints and writes the R3 analysis: `output/r3_analysis.csv` and `output/r3_analysis.png` (gap in days of every
   R3 flag against the decision) and suggests a tolerance that removes every unconfirmed flag and keeps every confirmed one.
5. `python main.py --scope team --r3-tolerance <days>` writes `output/tuned/flags.csv`, `output/tuned/cases.csv` and
   `output/tuning_before_after.csv` (no new Gemini or API calls) and prints whether any confirmed flag was lost.

The following review metrics cannot be reported until both members complete the case review and the exported SharePoint
list is imported: reviewer counts; Confirmed / FalsePositive / NeedsMoreInfo totals; precision per rule; the R3 chart and
selected tolerance; before/after case counts; reviewer workload reduction; and any precision loss attributable to Gemini
extraction errors. No values have been estimated or fabricated.

| Result | Value |
|---|---|
| Cases reviewed (Member 1 / Member 2) | Not available — review export not supplied |
| Confirmed / FalsePositive / NeedsMoreInfo | Not available — review export not supplied |
| Precision per rule (R1–R5) | Not available — requires imported review decisions (`output/rule_precision.csv`) |
| Chosen R3 tolerance and why | Not available — requires the measured review decisions and `output/r3_analysis.csv` |
| Cases before / after tuning | 39 / Not available — run tuning after importing reviews (`output/tuning_before_after.csv`) |

## 9. Extensions

Chosen (as required in the first week): **X4 Data-quality report** and **X6 Continuous integration**.

**X4 — data-quality report.** `python main.py --scope team --data-quality` writes `output/data_quality.html`: for every
column the type, empty values, distinct values, min/max or most frequent values; a chart for every numeric and date
column; the rejected rows by reason code; three observations computed from the data (rewrite them in our own words).
Checked: tests (`tests/test_data_quality.py`) on small data and on the real team file. Evidence: screenshot of `output/data_quality.html` — **Evidence not supplied.**

**X6 — continuous integration.** `.github/workflows/ci.yml` runs `ruff check .` and `pytest` on every push and pull request;
no secret is needed (the tests use fakes). Evidence still to produce: the status badge above (replace OWNER/REPO),
and **one failing run and its fix** (for example: push a commit with an unused import, show the red run, push the fix,
show the green run; link or screenshot). **Evidence not supplied.**

## 10. Known limitations

- Order values use the rate as the API returns it; no cross rates are computed.
- Q2 lists suppliers with at least one accepted proposal (all 6 have one).
- Possible improvements not implemented (they would change the counts against the reference): dates in the future,
  registration-style date checks.
- Gemini accuracy was measured on 10 short texts only.
- Everything runs from caches (`output/api_cache/`, `output/llm_cache.json`): a changed prompt or new messages need a live Gemini call and a key.
- The flow URL and the Gemini key are never stored in the repository, so F1 can only be tested with the owner's `FLOW_URL`.
- Review data (section 8) and Power Platform evidence (section 7) depend on Member 2 and the joint review.
