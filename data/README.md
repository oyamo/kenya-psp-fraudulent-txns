# OyamoPay phase-1 generator

Deterministic generator and validator for the phase-1 synthetic dataset: normal behaviour (N-01, N-03 to N-09;
N-02 is merged into N-03), FR-10 (SIM swap) and TB-C1 (prepayment with no shipment). No language model writes any row.

Built to the FINAL schema (16 checks), the FINAL catalogue, the final distribution spec and the row budget scoped to
phase 1: **974,500 rows** (970,000 normal, 1,500 FR-10, 3,000 TB-C1).

## Files

| File | Purpose |
|---|---|
| `params.yaml` | Every count, cap, distribution and mix target. Values are tagged sourced (S), derived (D) or assumption (A). |
| `oyamopay_generate.py` | Generator. `python oyamopay_generate.py --params params.yaml --seed 0 --scale 1.0 --out out/run` |
| `oyamopay_validate.py` | Schema checks 1-16 and quality gates Q2-Q14 that the files allow. Writes `validation_report.json`. Exit 1 if a schema check fails. |
| `tests/test_generator.py` | Determinism, caps on replay, no extra rows, no TF rows, SWIFT rule. `python -m unittest discover -s tests -v` |

Output: `transactions.csv`, `accounts.csv`, `parties.csv`, `alerts.csv`, `sim_events.csv`, `invoices.csv`,
`shipments.csv`, `ownership.csv` (header only), `lists.csv` (header only), `run_manifest.json`,
`validation_report.json`, `opening_balances.csv` (extra file, see deviations), `generator_sha256.txt`.

## Results: seed 0, full scale (974,500 rows)

Schema checks: **16 of 16 pass.**

| Gate | Result | Detail |
|---|---|---|
| Q1 schema | pass | 16/16 |
| Q2 caps | pass | 0 per-transaction, 0 daily, 0 balance violations (replayed in time order) |
| Q3 amount shape | pass | p10, p50 and p90 within 5% for all 11 streams (see report) |
| Q4 income | pass | 88.9% of individuals at or below KES 50,000 a month (target 89% +/- 2 pp) |
| Q5 mix | pass | Every scenario exactly on budget (0.0 pp deviation) |
| Q6 positive rate | **fails, expected** | 0.46% against 3.0% +/- 0.2 pp. Phase 1 scope (catalogue decision 10). |
| Q7 leakage | **fails, known** | Rail-only AUC for TB-C1 is 1.0: all 3,000 SWIFT rows are TB-C1. Reported, not hidden (catalogue decision 9). |
| Q8 coverage | pass | FR-10 and TB-C1 present in train, validation and test |
| Q9 holdout | pass | No holdout typologies in phase 1 |
| Q10 rail validity | pass | Schema checks 3 to 6 |
| Q11 modifiers | pass | No rows added by modifiers |
| Q12 determinism | pass | Two full runs with seed 0 give byte-identical CSVs |
| Q13 provenance | pass | Generator name and file hash set; `amlsim_commit` null |
| Q14 parameter record | pass | Every parameter group tagged sourced or assumption in the manifest |

Count shortfalls against the budget: none. Rows dropped by the cap replay and refilled from surplus: 5,267.

Phase split (time-based, EAT day): train 2025-01-01 to 2026-01-17; validation 2026-01-18 to 2026-04-09;
test 2026-04-10 to 2026-06-30. Holdout is empty in phase 1.

## Sources (tagged S in params.yaml)

- M-Pesa limits (KES 250,000 per transaction, KES 500,000 daily and balance) and PesaLink KES 500,000: TechCabal, 5 Sep 2025.
- Household income (89% at or below KES 50,000 a month): TIFA via Kenyans.co.ke, Sep 2026 (June 2026 survey, n = 2,048).
- Minimum wage KES 18,047 from 1 May 2026: WageIndicator, May 2026.
- FOR_PROFIT agents: FATF-GUID-13 para 120 (catalogue CTL-04).

The income mu (9.716) is derived from the TIFA point with sigma 0.9 (an assumption), so the median (about KES 16,600)
is not sourced.

## Decisions taken (from the catalogue and schema)

- `MPESA_P2P` is in the rail enum; FR-10 and N-09 use it, with both parties INDIVIDUAL.
- TB-C1 stays on SWIFT (inbound prepayment, then outbound onward payment). The rail therefore identifies TB-C1.
- Modifiers annotate base rows and copy the base label. Row count equals base row count.
- Positive targets are the rows the cases produce: FR-10 is 150 cases x 10 rows, TB-C1 is 1,500 cases x 2 rows.
- Normal counts are exact per scenario. A scenario short after the cap replay is refilled from surplus, and any
  shortfall that remains is reported in the manifest. Positive shortfalls abort the run.
- N-04 splits into M-Pesa B2B and RTGS with an exact RTGS count (2% of N-04).
- N-07 splits into December retail (60%) and term-start school-fee paybill payments (40%, purpose UTILITY).

## Assumptions (A-tagged, recorded in the manifest)

Amount medians and sigmas, opening balances, hour and calendar weights, group sizes, dormant bursts, FR-10 and TB-C1
amounts, TB onward ratio, FX placeholders (USD 129.0, `fx_source = placeholder`), and these changes made to meet the
balance cap and the party mix:

- A12: N-04 supplier median lowered from 20,000 to 4,000 (supplier inflows stay under the balance cap).
- A13: population sized from the party mix (152,500 individuals, 78,000 of them employees paid about 1.5 times each).
- A14: 40% of N-07 is school fees (term-start weeks), 60% December retail.
- A15: 2% of N-04 is RTGS.
- A16: 3,000 suppliers (from 800) so supplier inflows stay under the balance cap.

Party mix (distribution spec section 4): 170,000 parties; 90% individuals; 3% merchants (5,100); 0.5% agents (850,
flags only); 1% PEPs (1,700, flags only); 0.5% of organisations shell companies (85, label only); 40% of individuals
also hold a bank account (no activity).

## Known gaps and deviations

1. **M-Pesa B2C refund or payout** (distribution spec section 3) has no row in the 1,000,000-row budget, so it is not
   generated. Adding it changes the budget, so it needs a decision.
2. **Modifiers are annotations only.** EV and DQ flags are set on rows and change nothing else. The EV-01..07 and
   DQ-01..06 behaviours are not implemented.
3. **No overdraft check.** Debits are not limited by balance, so some business and individual accounts go negative.
4. **Dormant accounts are not dormant.** Bursts are 60 days apart, with 2 to 4 rows each, to meet the N-06 row count.
5. **Agents and PEPs are flags only.** No agent activity, and the domestic/foreign PEP split is not representable
   (`pep_relation` has no domestic or foreign value).
6. **Schema deviations.**
   - `opening_balances.csv` is an extra file. The caps can only be replayed with opening balances.
   - `declared_annual_income_kes` holds 12 times the monthly income (the spec gives monthly income).
   - Purpose `UTILITY` is used for school fees, since the enum has no school value.
7. **FX and caps.** FX rates are placeholders. SWIFT has no sourced cap, so none is applied to SWIFT or RTGS.
8. **Phase-1 scope.** Only FR-10 and TB-C1 positives exist. FR-01 to FR-09, ML-*, TB-01 to TB-05 and TF are not generated
   (catalogue and schema rules). The positive rate is therefore 0.46%, not 3%.
9. **Check 13 is vacuous** here because no feature table exists yet.

## Reproduce

```
cd oyamopay
python oyamopay_generate.py --params params.yaml --seed 0 --scale 1.0 --out out/phase1_s0
python oyamopay_validate.py --run out/phase1_s0 --params params.yaml
python -m unittest discover -s tests -v
```
