# Argentina Market Monitor

Run timestamp: 2026-12-01 01:19:13

## What changed this week

- The pipeline refreshed public data and updated the monthly analytical layer.
- Live sources: 5. Fallback sources: 0. Skipped sources: 1.
- The two v1 forecast targets remain monthly inflation and official USD/ARS.
- Financial-crime coverage refreshed around sanctions screening, FATF monitoring, and governance benchmarks.

## Latest readings

- Monthly inflation: 2.17 on 2026-10-31.
- Official USD/ARS: 1,632.57 on 2026-11-30.
- Selected model for inflation: Naive baseline (MAE 0.41).
- Selected model for official USD/ARS: SARIMAX (MAE 32.68).

## Model outlook

- Inflation forecast path: 2026-10-31: 1.93, 2026-11-30: 1.93, 2026-12-31: 1.93.
- Official USD/ARS forecast path: 2026-12-31: 1,638.10, 2027-01-31: 1,638.55, 2027-02-28: 1,638.59.

## Risks to the base case

- Official FX monthly change last printed 4.52, which may affect short-term inflation momentum.
- BADLAR stands at 22.40, keeping domestic rates as a key local conditioning variable.

## Global financial crime signals

- OFAC SDN coverage: 19629 entries across 72 programs (published 11/23/2026).
- UN consolidated sanctions list: 1008 total entries (generated 2026-12-01T00:00:04.055Z).
- FATF monitored jurisdictions snapshot: 22 grey-list jurisdictions and 3 high-risk jurisdictions in the verified 2026-02-13 snapshot.

## How this supports client work

- Turn public data into concise market-entry, country-risk, or screening-support briefs.
- Add a lightweight sanctions and jurisdictional context layer to consulting decks, diligence memos, and onboarding reviews.
- Show clients the difference between live official feeds, validated snapshots, and slow-moving structural benchmarks.

## Methodology note

- Sources used: bcra, datos_gob_ar, fred, world_bank, fatf_snapshot, ofac_sdn, un_consolidated, world_bank_governance.
- All series are standardized to a monthly analytical layer.
- Models included: naive baseline, 3-month moving average, and SARIMAX.
- Backtesting uses rolling one-step evaluation over the latest valid windows with MAE and RMSE.
- Forecast exogenous inputs are held constant at the latest observed lagged values for the 3-month horizon.
