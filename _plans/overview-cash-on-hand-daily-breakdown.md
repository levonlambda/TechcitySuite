# Technical Plan: Overview Cash on Hand Daily Breakdown

Spec: `_specs/overview-cash-on-hand-daily-breakdown.md`

## Approach Summary

Tapping a branch's Cash on Hand panel opens an `AlertDialog` listing one row per day of that branch's Running range, newest first, built entirely from data `OverviewActivity` already holds in memory (`summaryCache`, `runningByBranch`, `latestRetrievals`). No Firestore reads or writes are added.

Two new layout files and additions to one Kotlin file. The only existing code that is edited is the touch listener in `setupSwipeToRetrieve` (to recognise a tap) and one line in `bindCashBlock` (to attach the click action).

### Answers to the spec's open questions, as applied here

| Question | Answer | Effect on the plan |
|---|---|---|
| Missing days as rows | Keep them | Days with no End of Day report are rows reading "No End of Day report" |
| Today's cash | Leave out | No Today line in the dialog |
| Row date format | Numeric | Rows use `M/d/yyyy` via the existing `formatDisplayDate` |
| Dialog vs. full screen | Dialog | `AlertDialog` with a custom view |

**One deviation from the spec text, for your confirmation:** the spec says the sub-header range uses the retrieval confirmation's style ("20 Nov 2026 – 30 Nov 2026"). Since the rows are now numeric, this plan makes the sub-header numeric too ("11/20/2026 – 11/30/2026") so the dialog does not mix two date styles. Say so if you want the sub-header kept in the "20 Nov 2026" style.

---

## Files to Create

### 1. `app/src/main/res/layout/dialog_overview_cash_breakdown.xml`

Custom view for the dialog. Root: vertical `LinearLayout`, `wrap_content` height, horizontal padding 24dp, top padding 8dp.

| View | Id | Notes |
|---|---|---|
| `TextView` | `breakdownRange` | Covered range. 12sp, `@color/gray`, bottom margin 8dp. |
| `TextView` | `breakdownEmpty` | Empty-range message. 14sp, `@color/black`, `visibility="gone"`. |
| `ScrollView` | `breakdownScroll` | `layout_height="wrap_content"`, `layout_weight="1"`, so it shrinks to leave room for the footer when the list is long. |
| `LinearLayout` (inside the ScrollView) | `breakdownRows` | Vertical; rows are inflated into it. |
| `View` | (none) | 1dp divider, `@color/techcity_blue_light`, top margin 8dp. |
| `LinearLayout` (horizontal) | (none) | Footer row, vertical padding 8dp, outside the ScrollView so it stays visible. |
| `TextView` in footer | (none) | Text "Running total", 14sp bold, `@color/black`, weight 1. |
| `TextView` in footer | `breakdownTotal` | 16sp bold, `@color/techcity_blue`, end aligned. |

### 2. `app/src/main/res/layout/item_overview_cash_breakdown_row.xml`

One day. Root: horizontal `LinearLayout`, `match_parent` × `wrap_content`, vertical padding 6dp.

| View | Id | Notes |
|---|---|---|
| `TextView` | `rowDate` | Weight 1, 14sp, `@color/black`. |
| `TextView` | `rowAmount` | `wrap_content`, 14sp, `@color/black`, end aligned. Text and colour are overridden in code for a missing day. |

Both layouts use only colours that already exist (`gray`, `black`, `orange`, `techcity_blue`, `techcity_blue_light`). No new strings, colours, drawables or dimens.

---

## Files to Modify

### 1. `app/src/main/java/com/techcity/techcitysuite/OverviewActivity.kt`

**Part 1 — new data class** (after `RunningResult`)

```kotlin
/** One day of a branch's Running range. amount is null when the day has no End of Day report. */
data class CashDay(val date: String, val amount: Double?)
```

**Part 5 — new function `dailyCashForBranch`** (after `computeRunning`)

```kotlin
private fun dailyCashForBranch(branch: String, startDate: String, endDate: String): List<CashDay>
```

- Returns an empty list when `startDate > endDate`.
- Walks `summaryCache` once and builds a `date -> doc` map for this branch using the same resolution rule as `aggregateSummaries`: a document whose `storeLocation` equals `branch` is taken (a later one for the same date replaces an earlier one, as the map assignment in `aggregateSummaries` does); a document with a blank `storeLocation` is used only when `branch == primaryName` and no per-store document exists for that date.
- Maps `daysBetweenInclusive(startDate, endDate)` to `CashDay(date, doc?.let { cashFromSummary(it) })` and returns the list reversed (most recent first).
- `aggregateSummaries` itself is **not** edited or refactored; the rule is repeated in this small function to stay inside scope.

**Part 6 — new function `showCashBreakdown`** (after `renderCashOnHand`)

```kotlin
private fun showCashBreakdown(location: StoreLocationHelper.StoreLocationOption)
```

1. Return if `sectionStates[Section.CASH] != SectionState.CONTENT`, or if `runningByBranch[location.name]` is null.
2. Inflate `dialog_overview_cash_breakdown`.
3. **Empty range** (`running.isEmpty`): hide `breakdownRange` and `breakdownScroll`; show `breakdownEmpty` with "No uncollected days. Cash was last retrieved on {formatDateTime(last.recordedAt)}." when the latest retrieval has a `recordedAt`, otherwise "No uncollected days."; set `breakdownTotal` to `formatCurrency(0.0)`.
4. **Otherwise:** set `breakdownRange` to `"${formatDisplayDate(running.rangeStart)} – ${formatDisplayDate(running.rangeEnd)}"`. For each `CashDay` from `dailyCashForBranch(location.name, running.rangeStart, running.rangeEnd)`, inflate `item_overview_cash_breakdown_row` into `breakdownRows`:
   - `rowDate` = `formatDisplayDate(day.date)`
   - `rowAmount` = `formatCurrency(day.amount)`, or, when `amount` is null, the text "No End of Day report" in `@color/orange` (via `ContextCompat.getColor`).
   - Set `breakdownTotal` to `formatCurrency(running.amount)`, the same value the card shows.
5. Show `AlertDialog.Builder(this).setTitle("Cash on Hand — $display").setView(view).setPositiveButton("Close", null)`. Default cancel behaviour (tap outside, Back) is kept. The dialog is a snapshot; it is not updated if the Overview re-renders underneath it.

**Imports:** add `androidx.core.content.ContextCompat` if it is not already resolvable in this file (it is not currently imported).

**Part 6 — `bindCashBlock`** (one added line, directly before the existing `setupSwipeToRetrieve(panel, location)` call)

```kotlin
panel.setOnClickListener { showCashBreakdown(location) }
```

This sits after the early return for the Loading / Could-not-load states, so the panel has no click action in those states, as the spec requires.

**Part 8 — `setupSwipeToRetrieve`** (the touch listener currently consumes every event, so a click listener alone would never fire)

- `ACTION_DOWN`: after the existing assignments, add `view.isPressed = true` for tap feedback.
- `ACTION_MOVE`: inside the existing `if (!decided && …)` block, add `view.isPressed = false` once the direction is decided (the touch became a swipe or a scroll).
- `ACTION_UP`: capture whether this was a tap (`!decided && swipedCard == null`) before the existing logic, set `view.isPressed = false`, run the existing swipe/snap-back branch unchanged, then call `view.performClick()` when it was a tap.
- `ACTION_CANCEL`: add `view.isPressed = false`.
- Update the function's KDoc to mention that a touch which never exceeds touch slop is treated as a tap.

The swipe threshold, the direction decision, `snapBack`, `onSwipeComplete` and the password / confirmation / `recordRetrieval` flow are unchanged.

---

## Files Explicitly Unchanged

- `app/src/main/res/layout/item_overview_branch_card.xml` — `cashPanel` is already `clickable` and `focusable`.
- `app/src/main/res/layout/activity_overview.xml`, `item_overview_period_block.xml`.
- `OverviewSummaryCache.kt`, `CashRetrieval.kt`, `DailySummaryCalculator`, `Constants.kt`, manifest, `firestore.rules`.
- In `OverviewActivity.kt`: loading orchestration, fetchers, `aggregateSummaries`, `computeRunning`, period blocks, pickers, retrieval recording, date utilities.

---

## Implementation Order

1. Create `item_overview_cash_breakdown_row.xml`.
2. Create `dialog_overview_cash_breakdown.xml`.
3. `OverviewActivity.kt`: add `CashDay`, then `dailyCashForBranch`, then `showCashBreakdown` (and the import).
4. `OverviewActivity.kt`: add the click listener line in `bindCashBlock`.
5. `OverviewActivity.kt`: add tap handling to `setupSwipeToRetrieve`.
6. `./gradlew assembleDebug`; fix compile errors only.
7. Manual checks on a device:
   - Tap a branch's Cash on Hand: dialog opens with that branch's name, numeric dates, newest day on top.
   - Sum of the row amounts equals the footer and the card's Running figure.
   - The number of "No End of Day report" rows equals the card's "N days without End of Day report" warning.
   - A branch retrieved through yesterday shows the "No uncollected days" message and ₱0.00.
   - A long range scrolls while "Running total" stays visible.
   - Swipe left still opens the password prompt and retrieval flow; a swipe never opens the breakdown.
   - Vertical scrolling of the Overview that starts on the panel does not open the breakdown.
   - While Cash on Hand shows "Loading…" or "Could not load", tapping does nothing.
   - After recording a retrieval, reopening the breakdown shows the new range.

---

## Dependencies / Libraries

None new.

---

## Migration and Data Considerations

None. No Firestore documents, indexes, rules or cached-file format change. The on-device cache already keeps `date`, `storeLocation` and `cashFlowSummary`, which is everything the breakdown reads.

---

## Risks and Things to Watch

- **Tap vs. swipe on one view.** The tap is detected inside the existing touch listener. A press that drifts past touch slop counts as a swipe or scroll and will not open the dialog; this is intended but should be checked for feel on a real device.
- **Tap feedback.** Feedback relies on `isPressed` driving the `MaterialCardView` ripple. If no ripple shows on device, the fallback is to leave the panel without visual feedback; nothing else depends on it.
- **Footer vs. rows.** The footer shows the stored Running amount rather than re-summing the rows. `dailyCashForBranch` repeats the document resolution rule of `aggregateSummaries`; if the two ever disagree, the rows will not add up to the footer. The manual check in step 7 covers this.
- **Dialog height with long lists.** The `wrap_content` + `layout_weight="1"` ScrollView is expected to shrink so the footer stays on screen. Verify with a range of 60+ days; if the footer is pushed off, switch the ScrollView to a fixed maximum height.
- **Ranges reaching before last year.** The on-device cache drops End of Day documents dated before 1 January of the previous year. Days that old appear as "No End of Day report", consistent with how Running and the card's warning already count them.
- **Many rows.** Rows are inflated eagerly (no RecyclerView). A range of several hundred days is still only a few hundred small views; acceptable for a dialog opened on demand.
