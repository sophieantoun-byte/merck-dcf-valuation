# merck-dcf-valuation
FCFF DCF valuation of Merck &amp; Co in Python
# Merck & Co (MRK) – DCF Valuation in Python

FCFF discounted cash flow valuation of Merck, rebuilt in Python from my Excel model.

**Result:** Target price $121.53 vs $116 market price (+4.8%) → **Hold**

## Method
- Bottom-up beta: unlevered peer betas, relevered Damodaran industry beta (1.04)
- WACC 8.15%: CAPM cost of equity, synthetic-rating cost of debt, market-value weights
- 5-year FCFF forecast with reinvestment = growth / ROIC
- Gordon Growth terminal value (g = 2.5%)
- Reinvestment scenarios and WACC × g sensitivity table

## Key insight
Peer and regression betas (0.2–0.3) implied an unrealistic ~5% WACC, so I used
the industry beta. The sensitivity table shows the call moves from Sell to Buy
across realistic WACC and growth assumptions, which supports a Hold.

## Key risk
Keytruda, Merck's largest drug, loses US patent exclusivity around 2028.

Tools: Python (pandas, NumPy), Excel · Data: Refinitiv, Damodaran
