# Feature Spec: Overview Monthly and Yearly Sales Breakdown Dialog

## Description

Long pressing the **Monthly Sales** or **Yearly Sales** block of a branch card in the Overview opens a dialog for that branch and that period. It is the period counterpart of the Daily Sales breakdown dialog (`_specs/overview-daily-sales-breakdown-dialog.md`), with different content:

- **No Device / Accessory toggle and no list of individual items sold.** A month or a year holds too many sales for an item list to be useful.
- **Instead, a Transaction Detail modelled on the End of Day report's Transaction Detail:** Device Sales with its total and a breakdown by purchase type (Cash Sale, Home Credit Sale, Skyro Sale, Salmon Sale, In-House Sale), then Accessory Sales with its total and the same five-line breakdown.
- **A Total Sales line** that adds Device Sales and Accessory Sales. It equals the Monthly Sales or Yearly Sales total shown on the branch card.

Today the Monthly and Yearly blocks show one total split by purchase type, with devices and accessories added together. The owner cannot see how much of the month or year came from devices versus accessories, or how each of those splits by purchase type.

The dialog is read-only and is built from figures the Overview has already loaded for the Monthly and Yearly blocks, so it adds no Firestore reads or writes.

---

## Resolved Decisions

Carried over from the Daily Sales dialog unless an open question below changes them.

- **Long press opens the dialog; a normal tap still expands or collapses the block.** The long press works on the block's header row and anywhere on the expanded block beneath it.
- **Monthly follows the month picker.** The dialog shows whichever month the Monthly Sales block is currently showing: the current month by default, or the past month chosen in the header.
- **Yearly shows the current year**, the same year the Yearly Sales block shows.
- **Devices and accessories only.** Service fees and miscellaneous income are left out, because the Overview's Monthly and Yearly totals do not include them. This is what makes the dialog total match the card.
- **Amounts are sale amounts.** Each line sums the final price after discount, the same amount the card totals sum. For financed sales this is the full sale amount.
- **Same figures as the card.** The dialog uses the same sources as the block: the saved End of Day reports of the period, plus today's live sales when the period includes today.
- **No password to view.**
- **No data model change and no new Firestore queries.**

---

## Feature: Monthly and Yearly Sales Breakdown

### User Stories

**As the store owner**, I want to long press a branch's Monthly Sales and see device sales and accessory sales separately, so I know what made up the month's figure.

**As the store owner**, I want the same for Yearly Sales, so I can see the split for the year to date.

**As the store owner**, I want each of Device Sales and Accessory Sales broken down into Cash, Home Credit, Skyro, Salmon and In-House, so I can see how customers paid for each kind of product.

**As the store owner**, I want the dialog total to equal the Monthly or Yearly Sales total on the card, so I can trust both figures.

### UI/UX Flow

1. The owner opens the Overview. Each branch card shows its Monthly Sales and Yearly Sales blocks with their totals.
2. The owner long presses the Monthly Sales (or Yearly Sales) header of a branch, or anywhere on that block's expanded rows. The device gives its normal long press feedback.
3. A dialog opens:
   - **Title**, centred on one line, in the same style as the Daily Sales dialog:
     - Monthly: "Monthly Sales ({month} {year}) — {Branch display name}", e.g. "Monthly Sales (NOV 2026) — Kapatagan"
     - Yearly: "Yearly Sales ({year}) — {Branch display name}", e.g. "Yearly Sales (2026) — Kapatagan"
     - A long branch name makes the title text smaller rather than wrapping.
   - **Transaction Detail** heading.
   - **Device Sales** line with the period's device total, followed by five indented lines:
     - Cash Sale
     - Home Credit Sale
     - Skyro Sale
     - Salmon Sale
     - In-House Sale
   - **Accessory Sales** line with the period's accessory total, followed by the same five indented lines.
   - **Total Sales**: Device Sales + Accessory Sales, visually emphasised.
   - **Close** button.
4. The owner taps Close, taps outside the dialog, or presses Back. The dialog closes and the Overview is unchanged, including which block is expanded.

A normal tap on the header continues to expand or collapse the block. A long press does not also toggle it.

The Daily Sales long press keeps opening the Daily Sales dialog, unchanged.

### Visual Rules

- **Section colours** match the End of Day report and the Daily Sales dialog: the "Device Sales" label in TechCity blue, the "Accessory Sales" label in orange, and their amounts in bold black.
- **Breakdown lines** are indented under their section, in a smaller style than the section line, so the two section totals stand out.
- **Breakdown line labels and amounts** are black. (The labels were briefly colour coded like the End of Day report; that looked too colourful and was reverted.)
- **Percent:** each breakdown line shows a percent after its amount, in the same small gray style as the branch card. It is that purchase type's share of its own section total, so the five device percents describe Device Sales and the five accessory percents describe Accessory Sales. It is 0% when the section has no sales.
- **Counts** use thousands separators, e.g. "Cash Sale (1,234)".
- **Total Sales** uses the same emphasis as the Total Sales line of the Daily Sales dialog.
- If the content is taller than the screen, the breakdown scrolls and the title and Close button stay visible.

### Business Rules

- **Period, Monthly:** the first to the last day of the month the block shows. For the current month this runs up to today.
- **Period, Yearly:** 1 January of the current year up to today.
- **Sources:** the saved End of Day reports of the branch dated within the period, plus today's live completed device and accessory transactions for the branch when the period includes today. This is the same rule the block's total uses.
- **Branch assignment:** an End of Day report or a transaction with no branch recorded counts for the primary branch, the same rule the Overview uses. Where both a per-branch and an unassigned End of Day report exist for the same date, the per-branch one is used.
- **Device Sales:** the sum of the five device lines.
- **Accessory Sales:** the sum of the five accessory lines.
- **Each breakdown line:** the total sale amount of that kind (device or accessory) and that purchase type over the period.
- **Total Sales:** Device Sales + Accessory Sales. It must equal the Monthly Sales or Yearly Sales total on the branch card.
- **Cross-check with the card:** for each purchase type, the device line plus the accessory line equals that type's row on the card.
- **All five lines are always shown** under both sections, including those at ₱0.00, so the layout is the same every time.
- **Unrecognised purchase type:** a sale whose type is none of the five is not counted in the card total, and is also left out of the dialog.
- **Availability:** the long press works only while the block is showing figures. While it shows "Loading…" or "Could not load", a long press does nothing.
- **Read-only:** nothing in the dialog can be edited or tapped.

---

## Data Model

### Existing data read

Already loaded by the Overview for the Monthly and Yearly blocks; no additional queries.

- `daily_summaries` (End of Day reports): `date`, `storeLocation`, and `salesSummary`, which already stores devices and accessories separately, each with an amount per purchase type (cash, home credit, Skyro, Salmon, in-house). The Overview currently adds the two together; the dialog reads them apart.
- Today's `device_transactions` and `accessory_transactions`, held live by the Overview: `userLocation`, `transactionType`, `finalPrice`.

### New or modified data

None. No new collections, fields or indexes. The on-device End of Day cache already keeps `salesSummary` in full, so its format does not change.

---

## Firestore Cost Summary

| | Before | After |
|---|---|---|
| Reads when opening the dialog | n/a | 0 |
| Writes | 0 | 0 |

For the current month and the year, the Overview already holds the End of Day reports and today's sales. For a past month, the reports loaded when that month was picked are kept so the dialog can reuse them.

---

## Edge Cases and Error Handling

- **No sales in the period:** the dialog opens with every line at ₱0.00.
- **Only devices or only accessories sold:** the other section shows ₱0.00 on its total and on all five lines.
- **Block loading or failed:** the long press is ignored. The existing error row and Retry are unchanged.
- **Past month selected:** the title shows that month and the dialog shows that month's figures. Today's live sales are not added, as on the card.
- **Past month that failed to load:** the long press does nothing until Retry succeeds.
- **Days with no End of Day report:** those days contribute nothing, exactly as on the card. The dialog total still matches the card total. (See Open Question 4.)
- **Old End of Day reports with no device / accessory split saved:** they contribute ₱0.00 to both sections, which is also what they contribute to the card total today.
- **Today's sales change while the dialog is open:** the dialog keeps the figures from the moment it was opened. Reopening it shows the current figures.
- **Block collapsed:** the long press works on the header whether the block is expanded or collapsed.
- **Offline:** the dialog works from the already loaded figures if the block is showing them.
- **First day of the month or year:** the period holds only today's live sales; the dialog shows those.

---

## Open Questions

1. **Downpayment and balance lines.** The End of Day Transaction Detail shows "↳ Downpayment" and "↳ Balance (Receivable)" under each financed type (Home Credit, Skyro, Salmon, In-House). Your request lists only the five sale lines. Should the dialog show just the five lines per section (assumed), or also the downpayment and balance beneath the financed ones? - just the five lines per section.
2. **Counts.** Should each line show how many sales it covers, e.g. "Device Sales (42)" and "Cash Sale (30)", as the Daily Sales dialog does for its two summary lines? Assumed: yes, since the counts are already saved in the End of Day reports. - yes show how many sales it covers
3. **Zero lines.** Show all five lines even when a purchase type had no sales in the period (assumed), or hide the ₱0.00 lines? - yes show all five line even if no sales in the period. 
4. **Missing End of Day reports.** If some days in the period have no End of Day report, should the dialog say so (e.g. "3 days have no End of Day report"), or stay silent like the Monthly and Yearly blocks do today (assumed)? - stay silent
5. **Long press area.** Same as Daily Sales: the header row and the expanded block (assumed)? - yes
