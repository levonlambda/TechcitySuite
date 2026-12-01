# Feature Spec: Overview Cash on Hand Daily Breakdown

## Description

Make the **Cash on Hand** block of each branch card in the Overview tappable. Tapping it opens a breakdown of that branch's **Running** total: one row per day that has not yet been collected, showing the date and that day's cash total, with the most recent date on top.

Today the block shows only a single Running figure. The owner cannot see which days make up that figure, or which day is responsible for an unexpected amount, without opening each End of Day report one by one.

The breakdown is read-only. It uses the End of Day data the Overview has already loaded, so it adds no Firestore reads or writes.

---

## Resolved Decisions

- **The breakdown explains Running, not Today.** It covers exactly the days Running covers: from the day after the branch's last retrieval (or the configured Running start date if never retrieved) through yesterday. Today's live cash is not a row, because it is not part of Running and is not included in a retrieval.
- **The rows always add up to the Running figure on the card.** Each row's amount is the same End of Day "Cash" ledger total that Running sums (device cash + accessory cash + service cash in − cash out).
- **Tap opens the breakdown; swipe left still retrieves.** Both gestures live on the same block. The existing swipe-to-retrieve flow, its password prompt and its confirmation are unchanged.
- **Shown as a dialog over the Overview**, not a new screen. Closing it returns to the Overview exactly as it was.
- **No password to view.** The breakdown reveals nothing beyond what the Running figure and the End of Day reports already show to anyone who can open the Overview.
- **Days without an End of Day report are listed**, marked as having no report, rather than silently skipped. This shows the owner which days the existing "N days without End of Day report" warning refers to.
- **No data model change and no new Firestore queries.**

---

## Feature: Daily Breakdown of Running Cash

### User Stories

**As the store owner**, I want to tap a branch's Cash on Hand and see the cash total for each uncollected day, so I can understand what makes up the Running figure before I collect it.

**As the store owner**, I want the most recent day listed first, so the days I am most likely to be checking are visible without scrolling.

**As the store owner**, I want to see which days have no End of Day report, so I know which days to follow up on before trusting the Running figure.

### UI/UX Flow

1. The owner opens the Overview. Each branch card shows its Cash on Hand block with Today, Running, "Last retrieved" and, if applicable, the missing-reports warning, as today.
2. The owner taps the Cash on Hand block of a branch. The block gives normal tap feedback.
3. A dialog opens:
   - **Title:** "Cash on Hand — {Branch display name}"
   - **Sub-header:** the covered range, e.g. "20 Nov 2026 – 30 Nov 2026", using the same date style as the retrieval confirmation.
   - **List:** one row per day in the range, most recent date on top. Each row shows the date on the left and the day's cash total on the right, in the Overview's currency format.
   - **Day without a report:** the row shows the date and "No End of Day report" in the warning colour in place of an amount.
   - **Footer:** "Running total" with the same amount shown on the card, kept visible while the list scrolls.
   - **Close** button.
4. The list scrolls inside the dialog when there are more days than fit on screen.
5. The owner taps Close, taps outside the dialog, or presses Back. The dialog closes and the Overview is unchanged.

Swiping the block left continues to start the retrieval flow. A touch that turns into a swipe or a vertical scroll does not open the breakdown.

### Business Rules

- **Days listed:** every calendar date from the branch's Running range start through yesterday (Asia/Manila), inclusive. This is the same range the retrieval confirmation shows as "Covers".
- **Row amount:** the End of Day "Cash" ledger total for that branch and date, identical to what Running sums for that day.
- **Legacy reports:** an End of Day report with no store location counts for the primary branch, unless a per-store report exists for the same date. Same rule as Running.
- **Sort order:** date descending. The most recent uncollected day (normally yesterday) is first.
- **Zero and negative days:** a day whose report has a cash total of ₱0.00 or a negative total (cash out exceeded cash in) is listed with that amount. It is not treated as missing.
- **Missing days:** a date in the range with no End of Day report is listed as "No End of Day report" and contributes nothing to the total. The number of such rows equals the count in the card's warning.
- **Footer total:** equals the Running figure on the card.
- **Availability:** the block is tappable only while Cash on Hand is showing figures. While it shows "Loading…" or "Could not load", a tap does nothing.
- **Read-only:** nothing in the dialog can be edited, and rows are not tappable.

---

## Data Model

### Existing data read

- `daily_summaries` (already loaded and cached on the device by the Overview): `date`, `storeLocation`, `cashFlowSummary`.
- `cash_retrievals` (already loaded by the Overview): the latest retrieval's `rangeEnd` per branch, which sets where the Running range starts.

### New or modified data

None. No new collections, fields, indexes or model classes that are saved to Firestore.

---

## Firestore Cost Summary

| | Today | After change |
|---|---|---|
| Reads when opening the breakdown | n/a | 0 |
| Writes | 0 | 0 |

---

## Edge Cases and Error Handling

- **Nothing to collect:** the Running range is empty (the branch was retrieved through yesterday). The dialog opens with the message "No uncollected days. Cash was last retrieved on {date and time}." and a Running total of ₱0.00.
- **Never retrieved:** the range starts at the configured Running start date; the dialog lists every day from then through yesterday.
- **Long range:** a branch that has not been collected for months produces a long list. It scrolls within the dialog; the footer total stays visible.
- **Every day missing a report:** all rows read "No End of Day report" and the total is ₱0.00.
- **Cash on Hand loading or failed:** the tap is ignored. The existing section error row and Retry are unchanged.
- **Swipe in progress or retrieval dialogs open:** a tap does not open the breakdown while a block is swiped open for retrieval.
- **Data refreshes while the dialog is open:** the dialog keeps the figures from the moment it was opened. Reopening it shows the current figures.
- **Retrieval recorded:** after a retrieval, Running resets and the breakdown opened afterwards shows the new (normally empty) range.
- **Offline:** the breakdown works from the already loaded data if Cash on Hand is showing figures.

---

## Open Questions

1. **Missing days as rows.** The spec lists days without an End of Day report as "No End of Day report" rows. Should they instead be left out, so only days with a cash total appear? - would be a good idea to show no end of day report as an additional way for me to check that no end of day has been made
2. **Today's cash.** The spec leaves today out because it is not part of Running. Should today's live cash be shown as a separate, clearly labelled line above the list (not counted in the total)? - yes leave today out
3. **Row date format.** Proposed "30 Nov 2026" to match the retrieval confirmation. Would you prefer the weekday included ("Mon, 30 Nov 2026") or the Overview's numeric style ("11/30/2026")? - i prefer the numeric style
4. **Dialog vs. full screen.** A dialog is proposed. If uncollected ranges are routinely long, a full screen list may be easier to read. - dialog is better
