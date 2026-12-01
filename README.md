# Kenya PSP Fraudulent Transactions

This dataset is synthetic. It is based on my experience in the fintech industry, where I used that knowledge to model how payments, accounts and devices behave, and how fraud and laundering show up in them. It is not real customer data.

| File | Rows | Description |
|---|---|---|
| data/transactions.csv | 1,034,000 | Payments with rail, channel, device and a suspicious label. |
| data/accounts.csv | 239,000 | Accounts linked to their party and product. |
| data/parties.csv | 178,000 | People and organisations with type, country and flags. |
| data/device_events.csv | 4,875 | Device bindings, including attacker devices in fraud cases. |
| data/alerts.csv | 9,959 | One alert per suspicious case. |
| data/invoices.csv | 3,000 | Trade invoices used in trade-based laundering. |
| data/shipments.csv | 2,850 | Shipments linked to invoices, including phantom shipments. |
| data/opening_balances.csv | 239,000 | Opening balance per account. |
| data/ownership.csv | 0 | Ownership links (header only). |
| data/lists.csv | 0 | Screening list entries (header only). |

Licence: CC BY 4.0 (see LICENSE).
