# Methodology and findings

Infosys Limited, FY27 budget vs actual, actuals to Q2 FY27 (30 September 2026).
Amounts in INR crore. Variances: positive = favourable.

## Method in five steps

1. **Extract.** `fetch_financials.py` writes one standard data file: income statement,
   balance sheet and cash flow for the prior year (four quarters and full year) and the
   current year to date, plus segment revenue and profit, USD revenue and guidance.
2. **Budget.** Revenue is planned by segment: prior-year quarter x (1 + organic growth)
   x (1 + currency effect). Company growth is the midpoint of April 2026 guidance (2.5%);
   each segment is tilted by 25% of last year's relative growth, re-weighted so the total
   stays at 2.5%. The rupee is budgeted at the Q4 FY26 exit rate (92.07 per USD). Costs
   are ratios of revenue; cost of sales is the balancing line that delivers the 21.0%
   operating margin target (midpoint of guidance). Segment profit uses last year's
   segment margins, calibrated so segments add up to company EBITDA.
3. **Compare.** Budget vs actual by quarter and year to date for every income statement
   line and every segment.
4. **Explain.** Revenue variance = volume (reported constant-currency growth vs budget)
   + currency (everything else). The profit bridge takes both through at the budget
   margin and adds a ratio variance for each cost line; it closes to actual profit exactly.
5. **Re-forecast.** The remaining quarters are forecast from the latest guidance
   (1% to 2%), the latest exchange rate and year-to-date cost ratios, in three scenarios.

## Findings

| | Budget | Actual | Variance |
|---|---|---|---|
| Revenue, H1 | 94,529 | 97,455 | +2,926 (+3.1%) |
| of which volume | | | -512 |
| of which currency | | | +3,438 |
| Operating profit, H1 | 19,851 | 20,493 | +642 (+3.2%) |
| Operating margin, H1 | 21.0% | 21.0% | +3 bps |
| Net profit, H1 | 15,477 | 15,613 | +136 (+0.9%) |
| Revenue, full-year outlook (base) | 190,211 | 195,528 | +5,317 (+2.8%) |
| Operating profit, full-year outlook (base) | 39,944 | 41,116 | +1,172 (+2.9%) |

1. **The revenue beat is currency, not demand.** Organic growth was 1.9% against 2.5%
   planned. The rupee averaged about 95.3 per USD against 92.1 budgeted. Management cut
   growth guidance from 1.5-3.5% to 1-2% during the half.
2. **Margin is on plan but overheads are not.** Cost of sales ran about 38 bps better
   than budget; G&A was 387 over (8.5%) and selling and marketing 254 over (5.3%).
3. **Segment performance is uneven.** Financial Services (+917) and Energy, Utilities,
   Resources & Services (+695) are ahead; Hi-Tech (-518) and Retail (-313) are behind even
   with the currency tailwind. Life Sciences (+1,969) coincides with a rise of about
   4,350 in goodwill and intangibles, so part of it is probably acquired.
4. **Tax dilutes the beat.** An effective tax rate of 29.3% against 28.1% planned turns
   a 3.2% operating profit beat into a 0.9% net profit beat.
5. **Cash conversion is strong.** Free cash flow of 17,373 is 111% of net profit; billed
   DSO is 65 days.

## Limits of the analysis

- The budget is the analyst's, not the company's.
- Revenue variances flow to profit at the budgeted margin; the true drop-through of a
  currency move is higher for an exporter with rupee costs, and that difference appears
  inside the cost-ratio variances.
- Constant-currency growth as reported includes acquisitions, so "volume" here is not
  purely organic.
- Segment budgets assume last year's segment margins plus one company-wide calibration.

## Suggested resume lines

- Built a formula-driven FP&A budget-vs-actual model for Infosys (FY27, INR 1.9 lakh crore
  revenue) in Excel with 3,800 formulas, 22 integrity checks and a three-scenario rolling
  outlook; isolated a 3.1% H1 revenue beat as INR 3,438 crore of currency gain offsetting
  an INR 512 crore volume shortfall.
- Automated data extraction and model generation in Python (pandas, openpyxl, yfinance)
  so the full workbook and Power BI dataset rebuild for any listed company from one command.
- Designed a Power BI star schema with 51 DAX measures covering variance, margin, segment
  and outlook analysis.
