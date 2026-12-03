# 003 — Financial Forecasting

[Portfolio overview](../README.md) · [Excel workbook](financial-forecast.xlsx)

**Forecast period:** 2026  
**Data:** Simulated annual income statement and planning assumptions; amounts in ₦ millions.

## Executive summary

Under the illustrative base assumptions, the company could increase revenue from ₦150m to ₦165m and operating profit from ₦15m to ₦21.75m. Net profit is projected at ₦14.2m, an increase of 61.4% over 2025. The result depends on achieving revenue growth while improving the cost-of-sales ratio and limiting operating expense growth.

## Forecast assumptions

| Driver | Assumption |
| --- | ---: |
| Revenue growth | 10% |
| Cost of sales as a share of forecast revenue | 62% |
| Operating expense growth | 5% |
| Interest expenses | ₦4m |
| Tax rate on positive profit before tax | 20% |

## Projected income statement

| Particulars | 2025 actual (simulated) | 2026 forecast |
| --- | ---: | ---: |
| Revenue | 150.00 | 165.00 |
| Cost of sales | 96.00 | 102.30 |
| Gross profit | 54.00 | 62.70 |
| Operating expenses | 39.00 | 40.95 |
| Operating profit | 15.00 | 21.75 |
| Interest expenses | 4.00 | 4.00 |
| Profit before tax | 11.00 | 17.75 |
| Tax expenses | 2.20 | 3.55 |
| Net profit | 8.80 | 14.20 |

![Excel financial forecast preview](preview.png)

## Forecast methodology

1. Revenue = prior-year revenue × (1 + expected revenue growth).
2. Cost of sales = forecast revenue × assumed cost-of-sales ratio.
3. Gross profit = revenue − cost of sales.
4. Operating expenses = prior-year operating expenses × (1 + expected expense growth).
5. Operating profit = gross profit − operating expenses.
6. Profit before tax = operating profit − interest expenses.
7. Net profit = profit before tax − tax expense.

The tax calculation applies the illustrative tax rate only to positive pre-tax profit. No deferred tax, tax loss carryforwards or statutory tax provisions are modelled. The assumed 20% rate is not a claim about any jurisdiction's actual tax rules.

## Management use and risk analysis

Forecasting helps management align resources, budgets and operating decisions with business objectives. It provides a basis for evaluating whether planned revenue and cost targets may produce the required financial results.

Forecasts do not guarantee profitability. Inflation may raise input prices and operating costs. Changes in taxation, government policy, demand, supplier pricing or financing costs can alter results. In particular, the forecast assumes cost of sales improves from 64% of revenue in 2025 to 62% in 2026; if that improvement is not achieved, profitability will be lower than projected.

Management should review assumptions regularly, monitor actual results against projections and test the effect of less favourable sales or cost outcomes.

## Using the model

Open the Excel workbook and edit the highlighted assumptions in the forecast input area. The income statement, comparison percentages, chart and sensitivity table update from those cells. The input-status indicator flags missing or out-of-range assumptions. Review any warnings before interpreting the projected figures.

## Revenue growth sensitivity

The model tests revenue growth five percentage points below and above the active assumption, holding the cost-of-sales ratio, operating expenses, interest and tax assumptions constant.

| Revenue growth | Operating profit (₦m) | Net profit (₦m) |
| ---: | ---: | ---: |
| 5% | 18.90 | 11.92 |
| **10% (base)** | **21.75** | **14.20** |
| 15% | 24.60 | 16.48 |

Under the starting assumptions, a five-percentage-point reduction in expected revenue growth reduces net profit by ₦2.28m. This demonstrates why management should monitor sales performance and revisit projections when conditions change. These results isolate a single driver; they are not probability-weighted outcomes or a comprehensive downside scenario.

## Limitations

This is a one-year income statement projection, not an integrated three-statement financial model. It does not forecast cash flow, working capital, capital expenditure, borrowing movements or the statement of financial position. Revenue and costs are forecast in aggregate because no detailed driver data are available.

*Practice project. The portfolio overview explains the source of the data and AI-assisted preparation.*
