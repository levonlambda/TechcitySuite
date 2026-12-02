# Technical Plan: Overview Daily Sales Breakdown Dialog

Spec: `_specs/overview-daily-sales-breakdown-dialog.md`

Status: implemented. This document describes the design as built, including the changes requested while trying it on a device (see "Revision History" at the end).

## Approach Summary

Long pressing a branch's Daily Sales block opens an `AlertDialog` with a centred title, a fixed three-line Transaction Summary (Device Sales, Accessory Sales, Total Sales) and a Transaction Detail list that a Device / Accessory toggle switches between the devices and the accessories that branch sold on the day the Daily block is showing. Everything is built from transactions `OverviewActivity` already holds in memory. No Firestore reads or writes are added.

Two new layout files and additions to one Kotlin file. Existing code is edited in two places only: `loadDaily` keeps the transactions it already fetches for a past date, and `renderBranchCards` attaches the long press to the Daily block.

### Decisions applied

| Topic | Decision |
|---|---|
| Title | Centred, one line, with the date: "Daily Sales (11/30/2026) — Branch". No separate date row. |
| Summary | "Transaction Summary" heading, then three lines: Device Sales (n), Accessory Sales (n), Total Sales. No per-payment-type split. |
| Summary colours | As in the End of Day summary: "Device Sales" label `techcity_blue`, "Accessory Sales" label `orange`, both amounts bold black. |
| List | "Transaction Detail" heading, then a Device / Accessory toggle. The list shows one kind at a time. |
| Toggle look | Same as the End of Day report's Transaction Detail / Transaction Summary toggle: rounded pills, selected one filled blue with white text, the other outlined. Labels "Device" and "Accessory". |
| Starting tab | Device, unless only accessories were sold that day. |
| Order | By sale time, most recent at the **bottom**. |
| Row number | Each row starts with "#1", "#2", … in the style of the device transaction cards. Numbering follows time order and restarts on each tab. The sale time itself is not shown. |
| Purchase type | Coloured, named badge per row. A Cash sale paid by GCash, PayMaya, bank or card is "CASH". |
| Financed sales | Home Credit, Skyro, Salmon and In-House rows show a Downpayment line, including ₱0.00. Balance is not shown. |
| Long press target | The Daily Sales header row and the expanded block beneath it. |

---

## Files Created

### 1. `app/src/main/res/layout/dialog_overview_daily_sales.xml`

Custom view for the dialog. Root: vertical `LinearLayout`, `wrap_content` height, horizontal padding 24dp, top padding 20dp. The dialog has no `AlertDialog` title; the title is the first view of this layout.

| View | Id | Notes |
|---|---|---|
| `AppCompatTextView` | `salesTitle` | Centred title. Bold, `@color/black`, one line, auto-sized 13sp–20sp so a long branch name shrinks instead of wrapping. Bottom margin 12dp. |
| `TextView` | (none) | Heading "Transaction Summary". 13sp bold, `@color/techcity_blue`, bottom margin 4dp. |
| Row: label + amount | `deviceSalesLabel`, `deviceSalesValue` | Label "Device Sales (n)", 14sp, `@color/techcity_blue`. Amount 14sp bold, `@color/black`. |
| Row: label + amount | `accessorySalesLabel`, `accessorySalesValue` | Label "Accessory Sales (n)", 14sp, `@color/orange`. Amount 14sp bold, `@color/black`. |
| `View` | (none) | 1dp divider, `@color/techcity_blue_light`, vertical margin 6dp. |
| Row: label + amount | `totalSalesValue` (amount only) | Label "Total Sales", 14sp bold, `@color/black`. Amount 16sp bold, `@color/techcity_blue`. |
| `TextView` | (none) | Heading "Transaction Detail". 13sp bold, `@color/techcity_blue`, top margin 12dp, bottom margin 4dp. |
| Row of two `MaterialButton`s | `btnSalesDevices`, `btnSalesAccessories` | "Device" and "Accessory". Each 0dp × 40dp, weight 1, 12sp, not all caps, corner radius 20dp, 4dp gap between them. Initial XML styles mirror the End of Day toggle (filled / outlined); the selected state is applied in code. |
| `TextView` | `salesEmpty` | "No device sales" / "No accessory sales", set in code. 13sp, `@color/gray`, `visibility="gone"`, bottom padding 8dp. |
| `ScrollView` | `salesScroll` | `layout_height="wrap_content"`, `layout_weight="1"`, so the list shrinks and everything above it stays visible. |
| `LinearLayout` (inside the ScrollView) | `salesRows` | Vertical; rows are inflated into it. |

### 2. `app/src/main/res/layout/item_overview_daily_sale_row.xml`

One sold item. Root: vertical `LinearLayout`, top padding 10dp, holding a horizontal row and a divider.

| View | Id | Notes |
|---|---|---|
| `TextView` | `saleNumber` | Left column, 32dp wide. "#n". 12sp bold, `@color/techcity_blue` (the device transaction card's order number style). |
| `TextView` | `saleName` | Line 1, weight 1. 14sp bold, `@color/black`, `maxLines="2"`, `ellipsize="end"`. |
| `TextView` | `saleAmount` | Line 1, right. 14sp bold, `@color/black`. |
| `TextView` | `saleSpecs` | Line 2, weight 1. RAM/storage and colour, e.g. "6/256 · Black". 12sp, `@color/gray`, one line. Empty for accessories. |
| `TextView` | `saleTypeBadge` | Line 2, right. Purchase type. 10sp bold, `@color/white`, `@drawable/rounded_badge` background tinted in code, padding 8dp / 3dp. |
| `LinearLayout` | `saleDownpaymentRow` | Line 3, `gone` for Cash sales. Holds the label "Downpayment" (12sp, `@color/gray`, weight 1) and the amount. |
| `TextView` | `saleDownpayment` | Line 3, right. Downpayment amount. 12sp, `@color/gray`. |
| `View` | (none) | 1dp divider, `@color/light_gray`, top margin 10dp. |

The amount, the badge and the downpayment amount share one right-aligned column.

Both layouts use only existing colours and the existing `rounded_badge` drawable. No new strings, colours, drawables or dimens.

---

## Files Modified

### 1. `app/src/main/java/com/techcity/techcitysuite/OverviewActivity.kt`

**Imports:** `com.google.android.material.button.MaterialButton` (for the toggle). `ContextCompat` was already added by the Cash on Hand breakdown.

**Part 1 — new properties** (after `dailyFigures` / `monthlyFigures` / `yearlyFigures`)

```kotlin
// Transactions behind the Daily block when it shows a past date (today uses the live lists)
private var dailyTxDate: String = ""
private var dailyDeviceTx: List<Map<String, Any?>> = emptyList()
private var dailyAccessoryTx: List<Map<String, Any?>> = emptyList()
```

**Part 1 — new data class** (after `CashDay`)

```kotlin
/** One sold device or accessory for the Daily Sales breakdown. downpayment is null for Cash sales. */
data class SaleRow(
    val isDevice: Boolean,
    val name: String,
    val specs: String,
    val type: String,
    val amount: Double,
    val downpayment: Double?,
    val time: String
)
```

`time` is kept only as the sort key; it is not displayed.

**Part 3 — `loadDaily`** (three added lines; nothing else in the function changes)

After the existing `if (date != dailyDate) return@launch` check and before `renderDaily(...)`:

```kotlin
dailyDeviceTx = deviceTx
dailyAccessoryTx = accessoryTx
dailyTxDate = date
```

This is what makes a past date cost zero extra reads.

**Part 5 — new function `salesForBranch`** (after `dailyCashForBranch`)

```kotlin
private fun salesForBranch(branch: String): List<SaleRow>?
```

- Picks the source lists: `todayDeviceTx` / `todayAccessoryTx` when `dailyDate == todayDate`; `dailyDeviceTx` / `dailyAccessoryTx` when `dailyTxDate == dailyDate`; otherwise returns `null`.
- Keeps transactions where `branchKey(tx["userLocation"])` equals `branch` and `transactionType` is one of the five `AppConstants.TRANSACTION_TYPE_*` values. These are exactly the transactions `aggregateSalesByBranch` counts, so the totals match the card.
- Maps each to a `SaleRow`:
  - `amount` = `finalPrice`.
  - Device `name` = manufacturer + model, or "Unknown device" when both are blank. `specs` = RAM and storage joined with "/", then colour, joined with " · "; blank parts are left out.
  - Accessory `name` = `accessoryName`, or "Unnamed accessory" when blank; `specs` empty.
  - `downpayment` = `downpaymentAmount` from the matching nested map (`homeCreditPayment`, `skyroPayment`, `salmonPayment`, `inHouseInstallment`), defaulting to 0.0; `null` for Cash.
  - `time` = the transaction's `time` field (`HH:mm:ss`).
- Returns the rows sorted by `time` ascending, so the most recent sale is last.

**Part 6 — new functions** (after `showCashBreakdown`)

```kotlin
private fun showDailySalesBreakdown(location: StoreLocationHelper.StoreLocationOption)
private fun saleTypeLabel(type: String): String   // "CASH", "HOME CREDIT", "SKYRO", "SALMON", "IN-HOUSE"
private fun saleTypeColor(type: String): Int      // colour resource id
```

`showDailySalesBreakdown`:
1. Return if `sectionStates[Section.DAILY] != SectionState.CONTENT`, or if `salesForBranch(location.name)` is null.
2. Inflate `dialog_overview_daily_sales`.
3. `salesTitle` = "Daily Sales (${formatDisplayDate(dailyDate)}) — $display".
4. Split the rows into devices and accessories. Summary: count and sum of each, and their total, via `formatCurrency`.
5. Local function `styleToggle(button, selected)`: selected = `techcity_blue` background tint, white text, no stroke; unselected = transparent background, `techcity_blue` text, 1dp `techcity_blue` stroke. Same values `EndOfDayReportActivity` uses for its toggle.
6. Local function `showSales(showDevices)`:
   - Styles both toggle buttons.
   - Clears `salesRows` and scrolls the list back to the top.
   - Empty kind: shows `salesEmpty` ("No device sales" / "No accessory sales") and hides `salesScroll`; otherwise the reverse.
   - Inflates one `item_overview_daily_sale_row` per sale: `saleNumber` = "#${index + 1}", `saleName`, `saleAmount`, `saleSpecs`, `saleTypeBadge` (text from `saleTypeLabel`, background tinted with `saleTypeColor`), and, when `downpayment` is not null, `saleDownpayment` with `saleDownpaymentRow` made visible.
7. `btnSalesDevices` and `btnSalesAccessories` click listeners call `showSales(true)` / `showSales(false)`. The initial call is `showSales(devices.isNotEmpty() || accessories.isEmpty())`.
8. Show `AlertDialog.Builder(this).setView(view).setPositiveButton("Close", null)`. No `setTitle`. The dialog is a snapshot; it is not updated if today's figures change underneath it.

Purchase type badge colours, the same ones the branch card rows and the transaction lists use:

| Type | Label | Colour |
|---|---|---|
| Cash | CASH | `cash_dark_green` |
| Home Credit | HOME CREDIT | `red` |
| Skyro | SKYRO | `skyro_light_blue` |
| Salmon | SALMON | `orange` |
| In-House | IN-HOUSE | `purple` |

**Part 6 — `renderBranchCards`** (added inside the existing `blocks.forEach { (section, block) -> … }` loop, after the header's click listener; the click listener itself is untouched)

```kotlin
if (section == Section.DAILY) {
    // Long press the Daily block (header or expanded rows) for the sales breakdown
    val openBreakdown = View.OnLongClickListener {
        showDailySalesBreakdown(location)
        true
    }
    block.findViewById<View>(R.id.periodHeader).setOnLongClickListener(openBreakdown)
    block.findViewById<View>(R.id.periodContent).setOnLongClickListener(openBreakdown)
}
```

Returning `true` consumes the long press, so the header's tap (expand / collapse) does not also fire. Monthly and Yearly blocks got no long press under this plan; the same listener was later extended to them by `_plans/overview-period-sales-breakdown-dialog.md`, which opens `showPeriodSalesBreakdown` for those two blocks. That code shares this working tree and belongs to that plan.

---

## Files Explicitly Unchanged

- `app/src/main/res/layout/item_overview_period_block.xml`, `item_overview_branch_card.xml`, `activity_overview.xml`.
- `DailySummaryCalculator.kt`, `OverviewSummaryCache.kt`, `DeviceTransaction.kt`, `AccessoryTransaction.kt`, `Constants.kt`, manifest, `firestore.rules`.
- `EndOfDayReportActivity.kt`, `activity_end_of_day_report.xml`, `item_device_transaction.xml` and the transaction list activities. Their toggle look, summary colours, order number style and badge colours are mirrored, not shared or refactored.
- In `OverviewActivity.kt`: `loadTodayLive`, `aggregateSalesByBranch`, `inflatePeriodBlock`, the Cash on Hand breakdown, swipe-to-retrieve, pickers, date utilities and all summary-cache code.

---

## Implementation Order

1. Create `item_overview_daily_sale_row.xml`.
2. Create `dialog_overview_daily_sales.xml`.
3. `OverviewActivity.kt`: add the import, the three properties and `SaleRow`.
4. `OverviewActivity.kt`: add the three lines in `loadDaily`.
5. `OverviewActivity.kt`: add `salesForBranch`, `saleTypeLabel`, `saleTypeColor`, `showDailySalesBreakdown`.
6. `OverviewActivity.kt`: add the long press block in `renderBranchCards`.
7. `./gradlew assembleDebug`; fix compile errors only.
8. Manual checks on a device:
   - Long press the Daily Sales header and, when expanded, the rows beneath it: the dialog opens for that branch. A normal tap still expands / collapses and does not open the dialog.
   - The title is centred on one line and shows the date and the branch, including for a long branch name.
   - Total Sales equals the Daily Sales total on the card; Device Sales + Accessory Sales equals Total Sales.
   - Compare the three figures with the End of Day report's Device Sales and Accessory Sales for the same branch and day.
   - The toggle switches the list between devices and accessories and looks like the End of Day toggle. The summary does not change with the toggle.
   - Rows are numbered from #1 in time order with the most recent at the bottom; numbering restarts on each tab.
   - A Cash sale paid by GCash shows "CASH"; financed sales show a Downpayment line, including ₱0.00.
   - Pick a past date in the Daily picker, then long press: the title shows that date and the list its sales.
   - A day with only accessory sales opens on the Accessory tab; a tab with nothing sold shows its "No … sales" message.
   - Long pressing Monthly Sales or Yearly Sales opens the period dialog (see `_plans/overview-period-sales-breakdown-dialog.md`), not this one.
   - With many sales, the list scrolls and the title, summary and toggle stay visible.

---

## Dependencies / Libraries

None new. `MaterialButton` comes from the Material library the app already uses.

---

## Migration and Data Considerations

None. No Firestore documents, indexes, rules or cached-file format change. Past-date transactions are held in memory only, for the date currently shown, and replaced when another date is picked.

---

## Risks and Things to Watch

- **Sort key.** Sales are ordered by the `time` string (`HH:mm:ss`) that both transaction types store. A transaction with a blank or malformed `time` sorts to the top and takes the lowest numbers rather than its true position. Since the time is no longer displayed, this would not be visible in the dialog.
- **Opens at the earliest sale.** With the most recent sale at the bottom, a long day's latest sales need a scroll to reach.
- **Totals match by construction, not by reuse.** The dialog sums `finalPrice` over the five recognised types, the same rule `DailySummaryCalculator` applies, but through its own code. The manual comparison in step 8 guards against drift.
- **Dialog height changes with the toggle.** The list area is `wrap_content`, so switching between a long and a short tab resizes the dialog. If that is distracting, give the ScrollView a fixed height.
- **Dialog height with many sales.** The weighted `ScrollView` is expected to shrink so the content above it and the Close button stay on screen. Verify with 30+ sales.
- **Long press on the expanded rows.** `periodContent` has no press ripple, so the only feedback there is the standard long press vibration. The header keeps its ripple.
- **No "Today" marker.** The title shows the date only; it no longer says "(Today)" when the day shown is today.
- **Past date after a failed load.** If the Daily block shows "Could not load" for a past date, the long press does nothing until Retry succeeds, because no transactions are held for that date.

---

## Revision History

1 December 2026, after trying the first build on a device. Each change was requested by the owner unless noted.

| # | Change from the original plan |
|---|---|
| 1 | Added the "Transaction Summary" heading. |
| 2 | Rows reorganised into columns (item left; amount, badge and downpayment right-aligned). RAM and storage shown as "6/256". |
| 3 | Single mixed list replaced by a Device / Accessory toggle. |
| 4 | Toggle restyled to match the End of Day toggle and relabelled "Device" / "Accessory". |
| 5 | Sale time replaced by an order number in the device transaction card style; `saleTime` and `formatSaleTime` removed. |
| 6 | Per-row "Device" / "Accessory" tag removed. This one was inferred from change 3 rather than requested: the toggle already states the kind. |
| 7 | Summary labels colour coded and amounts made bold, as in the End of Day summary. |
| 8 | Title centred and merged with the date on one line; separate date row and the `AlertDialog` title removed. |
| 9 | Small-screen pass: item name reduced from 14sp to 13sp; a multi-word colour shows only its last word ("Sandy Titanium" → "Titanium"); the two pill buttons replaced by a tab strip attached to the top of the list (`tabSalesDevices` / `tabSalesAccessories`, each a text plus a 2dp underline; selected is TechCity blue, the other gray over a light gray line). `MaterialButton` is no longer used. Sections above that still describe the pill toggle are superseded by this row. |
