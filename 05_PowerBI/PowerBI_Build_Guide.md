# Power BI build guide

A .pbix file can only be saved by Power BI Desktop, so this folder gives you everything
needed to assemble the report in about 30 to 40 minutes. `Dashboard_Preview.html` shows the
target layout (open it in any browser).

The DAX and M in this folder were written for this data model but have not been run inside
Power BI Desktop. If a measure shows an error, check the table and column names first.

## 1. Load the data

1. Open Power BI Desktop, then **View > Themes > Browse for themes** and pick `FPA_Theme.json`.
2. **Get data > Text/CSV** and load the eight files in `data/`
   (or use the parameterised queries in `PowerQuery_M.txt`).
3. In **Model view** create these relationships (all many-to-one, single direction):

| From (many) | To (one) |
|---|---|
| FactFinancials[Account] | DimAccount[Account] |
| FactFinancials[Scenario] | DimScenario[Scenario] |
| FactFinancials[QuarterNo] | DimPeriod[QuarterNo] |
| FactSegment[QuarterNo] | DimPeriod[QuarterNo] |
| FactSegment[Segment] | DimSegment[Segment] |

   FactBridge and ModelInfo stay unrelated.
4. Sort columns: DimAccount[Account] by AccountOrder, DimPeriod[Period] by QuarterNo,
   DimScenario[Scenario] by ScenarioOrder, DimSegment[Segment] by SegmentOrder,
   FactBridge[Step] by StepOrder.

## 2. Add the measures

Open **DAX query view**, paste the whole of `DAX_Measures.dax`, and choose
**Update model with changes**. Format the `%` measures as percentages and the rest as
whole numbers.

## 3. Build the pages

**Page 1: Executive summary**
- Slicer: DimPeriod[Period] (tile style). Selecting nothing shows year to date.
- Cards: Revenue Actual, Operating Profit Actual, Operating Margin Actual, Net Profit Actual,
  FY Revenue Outlook. Put the matching `Variance %` measure in each card's reference label.
- Clustered column chart: axis DimPeriod[Period]; values Budget, Actual or Outlook, Prior Year;
  visual filter DimAccount[Account] = Revenue.
- Waterfall chart: category FactBridge[Step], values Bridge Value, visual filter
  FactBridge[StepType] = Change, plus a slicer or filter on FactBridge[Period]
  (YTD or a quarter).
- Text box or card: Headline measure.

**Page 2: Income statement variance**
- Matrix: rows DimAccount[Account]; values Budget LFL, Actual, Variance, Variance %,
  Prior Year LFL, YoY %. Filter DimAccount[AccountOrder] < 100.
- Conditional formatting on Variance and Variance %: font colour by field value =
  Variance Colour.

**Page 3: Segments**
- Matrix: rows DimSegment[Segment]; values Segment Revenue Budget, Segment Revenue Actual,
  Segment Revenue Variance, Segment Revenue Variance %, Segment Margin Actual,
  Segment Margin Variance bps.
- Bar chart: DimSegment[Segment] by Segment Revenue Variance (data colours by rules:
  below zero red, above zero green).
- Donut or treemap: Segment Revenue Mix.

**Page 4: Outlook**
- Matrix: rows DimAccount[Account]; values FY Budget, FY Outlook, FY Outlook vs Budget,
  FY Outlook vs Budget %.
- Line chart: DimPeriod[Period] by Operating Margin Actual and Operating Margin Budget.
- Card: ModelInfo value for OutlookScenario (the scenario is chosen in Excel on
  Assumptions!B10; rerun `export_powerbi.py` after changing it).

## 4. Refresh after a data update

Run `python run_pipeline.py --ticker <TICKER>` and press **Refresh** in Power BI.
The CSV names and columns never change, so the report keeps working for a new company.
