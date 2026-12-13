# AGENTS.md — Diagnostic Copilot

Rules for every coding agent in this repo. Codex builds; reviews are done by a different
agent (Claude) or a fresh Codex session, never the session that wrote the change.
CLAUDE.md contains one line: "Follow AGENTS.md".
This file is the source of truth. Any PDFs or older notes are background only; where they
disagree with this file, follow this file.

## Purpose
A prototype copilot for Australian ISP support agents troubleshooting NBN services.
On a live call it answers: whose fault is it (NBN, the ISP, the building, the customer's home,
or no fault), why, and what single test to run next. It drafts call notes and an NBN fault ticket.
This is a demo built on MADE-UP data only.

## Hard rules
1. The rules engine decides the verdict. The AI writer (later phase) only writes text and may
   never change the verdict, confidence, escalation or next test.
2. The engine is deterministic and pure: same input, same output. No network calls, no randomness,
   no clock reads inside `engine/`.
3. The engine must never see expected answers. Labels live in `eval/labels.csv` and are only
   read by `eval/run_eval.py` and tests.
4. Personal details (name, phone, address, service ID) are replaced with tokens such as
   [CUSTOMER] and [SERVICE_ID] by `engine/privacy.py` before any text reaches the AI writer.
5. No real customer data, Aussie Broadband or other employer material, internal procedures,
   screenshots, ticket examples, API keys or credentials anywhere in the repo. Made-up values only.
6. Every threshold lives in `engine/thresholds.py`, is marked `# PLACEHOLDER` with a
   `source:` comment, and is never presented as an official NBN figure.
7. Every rule has a unit test. Every bug becomes a test case before it is fixed.
8. Before any commit: `ruff check .`, `pytest`, `python eval/run_eval.py`.
   Do not commit if a test fails or any accuracy metric drops.
9. Do not change the data contracts below unless the current plan explicitly says so.
10. Keep pull requests small: one model, one technology's rules, or one module per PR.

## Tech stack
Python 3.11, Pydantic v2, pytest, ruff. Later phases: Ollama (qwen3:14b, configurable via
`OLLAMA_MODEL` in `.env`) for the AI writer; the front end is decided in Phase 6
(Streamlit or the existing HTML design behind a small FastAPI layer).

## Folder structure
```
diagnostic-copilot/
├── AGENTS.md / CLAUDE.md / README.md / pyproject.toml / .env.example
├── docs/design/          # exported UI design: index.html, mock-cases.json, logo files (reference only)
├── scenarios/            # one JSON file per practice case (INPUTS ONLY) + generate.py
├── engine/
│   ├── models.py         # Pydantic data contracts (below)
│   ├── loader.py         # loads and validates scenario files
│   ├── network_maps.py   # segments and owners per technology
│   ├── thresholds.py     # all thresholds, marked PLACEHOLDER
│   ├── rules/            # one module per technology: fttn.py, fttb.py, fttc.py, fttp.py, hfc.py, common.py
│   ├── verdict.py        # evidence -> verdict, status, confidence, still_possible, escalation
│   ├── next_test.py      # picks the single next test
│   ├── diagnose.py       # public entry point
│   └── privacy.py        # PII -> tokens (Phase 4)
├── ai/writer.py          # notes and ticket drafts (Phase 5)
├── eval/
│   ├── labels.csv        # expected answers per scenario step
│   └── run_eval.py       # metrics + confusion table
└── tests/
```

## Public engine API
```python
def diagnose(scenario: Scenario, completed_tests: list[TestResult] = []) -> Verdict: ...
```
`completed_tests` holds results the agent has entered (e.g. first-socket test -> "readings_stay_bad").
The engine merges the matching `follow_up` readings and re-evaluates.

## Data contracts (engine/models.py)

### Enums
- Technology: FTTP | FTTN | FTTC | FTTB | HFC
- HealthStatus: pass | degraded | fail | not_checked
- VerdictType: NBN | ISP | CUSTOMER_EQUIPMENT | NO_FAULT | NEED_MORE_INFO
- Owner: NBN | ISP | CUSTOMER_HOME | BUILDING | NEUTRAL
- Status: likely | confirmed
- Escalate: yes | no | after_next_test | decide_after_monitoring

### Scenario (input; never contains answers)
- scenario_id: str
- technology: Technology
- customer_report: str
- customer: {name, phone, address}  (fake values; used to test the privacy gate)
- service_id: str (fake)
- plan_speed_mbps: int
- service_health_summary: {connectivity, modem, performance, stability: HealthStatus}
- line_state (copper only, optional): {sync_down_mbps, sync_up_mbps, attainable_mbps,
  snr_margin_db, crc_errors_24h, dropouts_24h}
- line_history (optional): {dropouts_by_hour_7d: 7 x 24 ints, crc_errors_by_hour_24h: 24 ints}
- isp_data: {outage_in_area: bool, pppoe_session: "up"|"down", ip_address: "ok"|"unavailable",
  modem_online: bool}
- wifi (optional): {band, rssi_dbm, rssi_dbm_near_modem}
- ncd_lights (FTTC, optional): {power, connection, dsl, lan}
- ntd_flaps (HFC, optional): {first_test, second_test}
- unid_port (FTTP, optional): {router_port, service_port, mac_seen: bool, fibre_signal: "ok"|"lost"}
- follow_up: {test_id: {outcome_id: <partial readings that replace the originals>}}

### TestResult
- test_id: str, outcome_id: str

### Evidence
- rule_id: str, points_to: Owner, segment: str, detail: str

### NextTest
- id: str, name: str, instruction: str

### Verdict (output)
- verdict: VerdictType
- headline: str
- status: Status
- confidence: float 0–1 (must be < 0.85 unless status is confirmed)
- still_possible: list[str] (empty when confirmed)
- escalate_to_nbn: Escalate (never "yes" while a test that could rule out the home is pending)
- evidence: list[Evidence]
- next_test: NextTest | None

### Label (eval/labels.csv, one row per scenario step)
scenario_id, completed_tests (e.g. "first_socket:readings_stay_bad" or empty), expected_verdict,
expected_next_test, expected_escalate, source (generated | hand-written | public pattern), notes

## Accuracy targets (eval/run_eval.py reports all six plus a confusion table)
| Metric | Target |
|---|---|
| Verdict accuracy | ≥ 90% |
| NBN escalation precision | ≥ 90% |
| False escalations on healthy or home-side cases | ≤ 5% |
| Next-test match | ≥ 80% |
| Personal-detail leaks into AI prompts | 0 |
| AI text contradicting the verdict | 0 |
Report results as "accuracy on test scenarios", never as real-world performance.

## How to work on each task
1. Write a short plan and show it to the user. Wait for approval before coding.
2. Work on a new branch: feat/<task>.
3. Write the tests first, then the code, until ruff, pytest and eval/run_eval.py pass.
4. Open a pull request against main with a short summary of what changed and why.

## Review checklist (for the reviewer)
- Does any engine code read labels or `expected` fields?
- Is every threshold in thresholds.py and marked PLACEHOLDER?
- Can escalation be "yes" while an isolation test is pending?
- Is confidence ≥ 0.85 with status "likely"?
- Does every new rule have a test, including one case where it must NOT fire?
- Any real-looking personal data, employer material or secrets?
- Suggest 3 test cases that could break this change.
