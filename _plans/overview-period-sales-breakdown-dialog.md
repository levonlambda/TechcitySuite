# Technical Plan: Overview Monthly and Yearly Sales Breakdown Dialog

Spec: `_specs/overview-period-sales-breakdown-dialog.md`

## Answers applied from the spec

| Question | Answer |
|---|---|
| Downpayment / balance lines | Not shown. Five sale lines per section only. |
| Counts | Shown on the two section lines and on every breakdown line, e.g. "Cash Sale (30)". |
| Zero lines | All five lines always shown, including ₱0.00. |
| Missing End of Day reports | Dialog stays silent. |
| Long press area | Header row and expanded block, same as Daily Sales. |

## Approach

The dialog recomputes its figures when it opens, from the same inputs the block's total uses, but keeps devices and accessories apart:

- **Saved days:** the End of Day documents of the period, picked with the same rule as `aggregateSummaries` (per-store document wins over a legacy one; legacy documents count only for the primary branch). `salesSummary.devices` and `salesSummary.accessories` are parsed separately with `DailySummaryCalculator.parseSalesSummary`, which already returns count and amount per type.
- **Today:** when the period includes today, the branch's rows of `todayDeviceTx` / `todayAccessoryTx` run through `DailySummaryCalculator.processDeviceSales` / `processAccessorySales`.

| Block | Documents | Range | Today added |
|---|---|---|---|
| Yearly | `summaryCache` | 1 Jan – yesterday | Yes |
| Monthly, current month | `summaryCache` | 1st of month – yesterday | Yes |
| Monthly, past month | documents kept from `loadMonthly` | 1st – last of month | No |

Section and grand totals are the sum of the five line amounts, the same way `SalesFigures.total` is computed, so the dialog total equals the card total. No Firestore reads or writes.

## Files to create

### `app/src/main/res/layout/dialog_overview_period_sales.xml`

Vertical layout, same padding and title style as `dialog_overview_daily_sales.xml`:

- `periodSalesTitle`: centred, bold, one line, auto-shrinking title.
- "Transaction Detail" heading.
- Weighted `ScrollView` holding:
  - Device Sales row: `periodDeviceLabel` (TechCity blue) + `periodDeviceValue` (bold black)
  - `periodDeviceLines`: container for the five device lines
  - Accessory Sales row: `periodAccessoryLabel` (orange) + `periodAccessoryValue` (bold black)
  - `periodAccessoryLines`: container for the five accessory lines
- Divider, then "Total Sales" row with `periodTotalValue` (same emphasis as the Daily dialog), outside the scroll so it stays visible.

### `app/src/main/res/layout/item_overview_period_sale_line.xml`

One indented breakdown line: `lineLabel` (e.g. "Cash Sale (30)") and `lineAmount`.

**Revision 1 (1 December 2026, requested after the first build):** the label of each breakdown line was coloured to match the End of Day report's Transaction Detail. Reverted by revision 2.

**Revision 2 (2 December 2026, requested after seeing revision 1 on a device):**

- Breakdown line labels are black again (set in the row layout; no colour assigned in code).
- Each breakdown line gains `linePercent` after the amount, in the same style as the branch card's percent column (12sp gray, min width 34dp). It is that line's share of its own section total (device or accessory), from the existing `formatPercent`.
- `periodDeviceValue` and `periodAccessoryValue` get a 38dp end margin so they stay in the same column as the line amounts. `periodTotalValue` has no margin and sits at the right edge (it briefly had the margin too; removed on request since Total Sales has no percent).
- Counts use thousands separators through a new `formatCount` helper ("Cash Sale (1,234)"), on section lines and breakdown lines.

Applies to both the Monthly and the Yearly dialog (`fillLines` in `showPeriodSalesBreakdown`).

## File to modify

### `app/src/main/java/com/techcity/techcitysuite/OverviewActivity.kt`

1. **Part 1, properties:** add `monthlyDocsMonth` and `monthlyDocs`, the End of Day documents behind the Monthly block when it shows a past month.
2. **Part 1, data classes:** add `SaleLine(count, amount)` and `KindSales` (five `SaleLine`s, `count`, `total`, `plus`, `from(SalesSummary)`).
3. **Part 3, `loadMonthly`:** after the "picker moved on" check, keep `docs` and `month` in the two new properties.
4. **Part 5:** add `periodSalesForBranch(section, branch): Pair<KindSales, KindSales>?` (devices, accessories). Returns null when a past month's documents are not held.
5. **Part 6:** add `showPeriodSalesBreakdown(section, location)`: guards on the section's state, builds the title ("Monthly Sales (NOV 2026) — Branch" / "Yearly Sales (2026) — Branch"), fills the two sections and the total, shows an `AlertDialog` with a Close button.
6. **Part 6, `renderBranchCards`:** the existing Daily-only long press listener is extended to all three blocks; Daily still opens `showDailySalesBreakdown`, Monthly and Yearly open `showPeriodSalesBreakdown`.

## Other uncommitted work in the same working tree

These changes are not part of this plan. They were requested separately for the Daily Sales dialog and are recorded in `_plans/overview-daily-sales-breakdown-dialog.md` (Revision History, row 9) and its spec:

- `dialog_overview_daily_sales.xml`: the Device / Accessory pill buttons replaced by an underlined tab strip, with `styleToggle` replaced by `styleTab` and the `MaterialButton` import removed in `OverviewActivity.kt`.
- `item_overview_daily_sale_row.xml`: `saleName` text size 14sp → 13sp.
- `OverviewActivity.kt` (`salesForBranch`): a multi-word colour shows only its last word.

## Implementation order

1. The two layouts.
2. Properties and data classes.
3. `loadMonthly` change.
4. `periodSalesForBranch`.
5. `showPeriodSalesBreakdown`.
6. Long press wiring.
7. `./gradlew assembleDebug`.

## Dependencies and data

No new libraries. No Firestore, model or cache format changes.

## Manual checks

- Long press Monthly and Yearly on header and on expanded rows: dialog opens; a tap still expands or collapses.
- Total Sales equals the block's total, for each branch.
- For each purchase type, device line + accessory line equals that row on the card.
- Pick a past month: title and figures follow it; today's sales are not added.
- Make a sale today: reopen the dialog and see current month and year figures include it.
- Daily Sales long press still opens the Daily dialog.
- Long press while a block shows "Loading…" or "Could not load" does nothing.

## Risks

- **Totals drifting from the card.** The document selection rule is repeated in `periodSalesForBranch` rather than shared with `aggregateSummaries`, to avoid refactoring existing code. If that rule changes later, both places must change.
- **Counts from old reports.** Counts come from what each End of Day report saved; a report saved without counts contributes 0 to the count but its amount still counts.
- **Past month held in memory.** One month of End of Day documents is kept after a past month is picked; this is small (one trimmed document per branch per day).
