# Kenya PSP fraudulent transactions (synthetic)

This dataset is **synthetic**. It imitates Kenyan mobile-money and bank payments across M-Pesa, PesaLink, RTGS and SWIFT, with fraud, trade-based laundering and layering patterns labelled. It is not real customer data.

I built it from my own experience working in the fintech industry. I used that knowledge to model how payments, accounts, devices and channels behave, and how the fraud and laundering patterns show up in them. The notebook trains a model on this data.

## Files

| File | Rows | Description |
|---|---|---|
| `data/transactions.csv` | 1,034,000 | One row per payment, with rail, channel, device, amounts, timing and the suspicious label. |
| `data/accounts.csv` | 239,000 | One row per account, linked to its party and product. |
| `data/parties.csv` | 178,000 | One row per person or organisation, with type, country and flags. |
| `data/device_events.csv` | 4,875 | Device-binding events, including attacker devices in fraud cases. |
| `data/alerts.csv` | 9,959 | One alert per suspicious case, linked to the transactions it covers. |
| `data/invoices.csv` | 3,000 | Trade invoices used by the trade-based laundering patterns. |
| `data/shipments.csv` | 2,850 | Shipments linked to invoices, including phantom shipments. |
| `data/opening_balances.csv` | 239,000 | Opening balance for each account. |
| `data/ownership.csv` | 0 | Ownership links (header only in this version). |
| `data/lists.csv` | 0 | Screening list entries (header only in this version). |

Supporting files in `data/`: `README.md`, `run_manifest.json` (generator parameters and row counts), `validation_report.json` (validation checks), `dataset-metadata.json` and `generator_sha256.txt`.

## Notebook

`notebook.ipynb` is the executed modelling notebook: data checks, exploratory analysis, leakage audit, feature engineering, model comparison and tuning, evaluation by typology, and a holdout check.

## Licence

Released under CC BY 4.0. See `LICENSE`.
