# Coal trade finance: deal analysis

**The question:** should a Singapore fund buy 50,000 t of Indonesian 4,200 GAR coal at US$80/t and resell it at US$83/t, with payment in 60 days under a bank letter of credit, structured as a murabaha?

**My answer:** not yet. Go to due diligence, don't commit money. The margin is worth chasing, but the buyer, the issuing bank and the documents are all unverified, and those are where the risk sits.

| Base case (USD) | |
|---|---|
| Capital deployed | 4,030,000 |
| Net profit | 120,000 |
| Return over 60 days | 2.98% |
| Simple annualised return | 18.1% (XIRR 19.5%) |
| Break-even sale price | 80.60 / t |

## What breaks it
- **Buyer walks away before the resale is binding,** and the coal has to be sold 15% lower: about **US$0.5m loss**.
- **Payment arrives 30 days late:** the annualised return drops to **12.1%**. The profit stays the same, because under a murabaha the markup can't be raised for late payment.
- **The bank or the buyer defaults:** recovering 80% after 180 days means a **US$0.7m loss**. Recovering nothing means losing everything.

## Files
- [`trade-finance-model.xlsx`](trade-finance-model.xlsx), four tabs:
  - supplier financials from Geo Energy's SGX filings;
  - the transaction model (inputs only in B4:B14);
  - downside scenarios and a price × days table;
  - sources.
- [`investment-recommendation.pdf`](investment-recommendation.pdf): the one-page memo.
- [`transaction-flowchart.pdf`](transaction-flowchart.pdf): who pays whom, in what order.

## Data used
- Geo Energy Resources' 3Q2026 business update (a public coal producer, used only as a stand-in supplier).
- Weekly ICI4 coal price indication for 4 Dec 2026.
- ICC UCP 600, the rules for letters of credit.
- Bank Negara Malaysia's murabaha standard.

Links are in the model's Sources tab.

## What I'd check next with real deal data
- The issuing bank's credit rating and country.
- The buyer's financials.
- Whether 18% annualised is realistic for bank-backed paper. If the risk truly sits with a strong bank, the margin should be thinner, so a fat margin is a question to ask.

## Related projects
- [private-credit-fund-nav-review](https://github.com/vihaankhurana2002-beep/private-credit-fund-nav-review): the same deal inside a fund, with monthly NAV checks.
- [bank-reconciliation-tool](https://github.com/vihaankhurana2002-beep/bank-reconciliation-tool): Python tool that matches the bank statement to the fund's ledger.

---
*Case study by Vihaan Khurana, NTU Mechanical Engineering with a Second Major in Entrepreneurship. Built from public information. Deal terms are illustrative; not investment advice and not connected to any real transaction or firm.*
