# Feature Spec: Overview Daily Sales Breakdown Dialog

## Description

Long pressing the **Daily Sales** block of a branch card in the Overview opens a dialog for that branch and the selected day. The dialog has two parts:

1. **Transaction Summary**, modelled on the "Daily Transactions Summary" card of the End of Day report: Device Sales, Accessory Sales, and the total of both. The total equals the Daily Sales total shown on the branch card.
2. **Transaction Detail**: the devices or the accessories sold by that branch that day, switched with a Device / Accessory toggle. Each item carries a clear indicator of how it was purchased: Cash, Home Credit, Skyro, Salmon or In-House.

Before this feature the Daily Sales block showed only one total split by payment type. The owner could not see how much came from devices versus accessories, or which items were sold, without opening the End of Day report or the transaction lists for that branch.

The dialog is read-only and is built from the transactions the Overview has already loaded for the Daily Sales block, so it adds no Firestore reads or writes.

---

## Resolved Decisions

- **Long press opens the dialog; a normal tap still expands or collapses the block.** The long press works on the Daily Sales header row and anywhere on the expanded block beneath it. Monthly Sales and Yearly Sales are not affected.
- **The dialog follows the Daily date picker.** It shows whichever day the Daily Sales block is currently showing: today by default, or the past date chosen in the header.
- **Devices and accessories only.** Service fees and miscellaneous income, which the End of Day summary also lists, are left out, because the Overview's Daily Sales total does not include them. This is what makes the dialog total match the card.
- **Amounts are sale amounts.** Each item shows its final price after discount, the same amount the Daily Sales total sums. For financed sales this is the full sale amount.
- **Financed sales also show the downpayment.** Home Credit, Skyro, Salmon and In-House items show a Downpayment line, including when it is ₱0.00. The balance is not shown.
- **The summary keeps to three lines.** Device Sales, Accessory Sales and Total Sales. The split by payment type, already on the branch card, is not repeated.
- **Devices and accessories are listed separately**, switched by a toggle, rather than mixed in one list.
- **The list is in time order with the most recent sale at the bottom.**
- **Each item is numbered instead of showing its time.** The number follows the order of sale and uses the same look as the order number on the device transaction cards.
- **The indicator is the transaction type**, shown as a coloured label that also carries the name in text, so it is readable without relying on colour alone. A Cash sale paid by GCash, PayMaya, bank transfer or credit card is labelled **Cash**, the same way the Overview's Cash row counts it.
- **The dialog borrows the End of Day report's look** for the summary colours and the toggle, so the two screens read the same way.
- **No password to view.**
- **No data model change and no new Firestore queries.**

---

## Feature: Daily Sales Breakdown

### User Stories

**As the store owner**, I want to long press a branch's Daily Sales and see device sales, accessory sales and their total, so I know what made up the day's figure.

**As the store owner**, I want to see every device and every accessory sold that day, so I can see exactly what was sold without opening another screen.

**As the store owner**, I want to switch between devices and accessories, so the few high-value device sales are not buried among many small accessory sales.

**As the store owner**, I want each sold item clearly marked as Cash, Home Credit, Skyro, Salmon or In-House, so I can tell at a glance how it was purchased.

**As the store owner**, I want financed sales to show the downpayment, so I can see how much was actually collected at the counter.

**As the store owner**, I want the dialog total to equal the Daily Sales total on the card, so I can trust both figures.

### UI/UX Flow

1. The owner opens the Overview. Each branch card shows its Daily Sales block with the day's total.
2. The owner long presses the Daily Sales header of a branch, or anywhere on the block's expanded rows. The device gives its normal long press feedback.
3. A dialog opens:
   - **Title**, centred on one line: "Daily Sales ({date}) — {Branch display name}", with the date in the Overview's numeric style, e.g. "Daily Sales (11/30/2026) — Kapatagan". A long branch name makes the title text smaller rather than wrapping.
   - **Transaction Summary** heading, followed by three lines that stay visible while the list scrolls:
     - Device Sales, with the number of devices sold in brackets, and their total amount
     - Accessory Sales, with the number of accessories sold in brackets, and their total amount
     - Total Sales: the sum of the two, visually emphasised
   - **Transaction Detail** heading, followed by:
     - A toggle with two tabs, **Device** and **Accessory**. The selected one is underlined.
     - The list of the selected kind. Each item shows:
       - its number ("#1", "#2", …) on the left
       - the item: for a device, manufacturer and model, with RAM/storage and colour beneath when recorded (e.g. "6/256 · Black"); for an accessory, its name
       - on the right, in one aligned column: the sale amount, the purchase type indicator beneath it, and for financed sales the downpayment amount beneath that, labelled "Downpayment"
   - **Close** button.
4. The owner taps the other toggle button. The list switches to that kind, starting from the top. The summary does not change.
5. The owner taps Close, taps outside the dialog, or presses Back. The dialog closes and the Overview is unchanged, including which block is expanded.

A normal tap on the Daily Sales header continues to expand or collapse the block. A long press does not also toggle it.

### Visual Rules

- **Summary colours** match the End of Day report's summary: the "Device Sales" label in TechCity blue, the "Accessory Sales" label in orange, and both amounts in bold black.
- **Toggle** is a tab strip attached to the top of the list: "Device" and "Accessory" side by side, the selected one in TechCity blue with a blue underline, the other in gray. (It first copied the End of Day report's two rounded buttons; that looked out of place on narrow phones.)
- **Colour of a device** shows only the last word when it has several, e.g. "Sandy Titanium" shows as "Titanium".
- **Item names** are slightly smaller than the amount so they fit narrow phones.
- **Item number** matches the order number on the device transaction cards: small, bold, TechCity blue.
- **Purchase type indicator** colours match the payment rows on the branch card and the badges in the transaction lists:

| Purchase type | Label | Colour |
|---|---|---|
| Cash | CASH | Dark green |
| Home Credit | HOME CREDIT | Red |
| Skyro | SKYRO | Light blue |
| Salmon | SALMON | Orange |
| In-House | IN-HOUSE | Purple |

### Business Rules

- **Which transactions:** completed device and accessory transactions dated the selected day and belonging to the branch. These are the same transactions the Daily Sales block is computed from.
- **Branch assignment:** a transaction with no branch recorded counts for the primary branch, the same rule the Overview uses.
- **Device Sales:** count and sum of final price over the day's device transactions for the branch.
- **Accessory Sales:** count and sum of final price over the day's accessory transactions for the branch.
- **Total Sales:** Device Sales + Accessory Sales. It must equal the Daily Sales total on the branch card.
- **The summary covers both kinds at all times.** The toggle changes only the list.
- **Starting tab:** Device, unless the day had only accessory sales, in which case Accessory.
- **Order:** by time of sale, earliest first, so the most recent sale is at the bottom.
- **Numbering:** starts at #1 for the earliest sale and restarts on each tab.
- **Purchase type indicator:** taken from each transaction's type. The five recognised types are Cash, Home Credit, Skyro, Salmon and In-House.
- **Downpayment:** shown for the four financed types, taken from the downpayment recorded on the sale; ₱0.00 when none was recorded. Not shown for Cash sales.
- **Unrecognised type:** a transaction whose type is none of the five is not counted in the Overview's Daily Sales total. To keep the totals matching, it is also left out of the dialog's summary and list.
- **Voided or otherwise not completed transactions:** not shown and not counted, as in the Daily Sales block.
- **Availability:** the long press works only while Daily Sales is showing figures. While it shows "Loading…" or "Could not load", a long press does nothing.
- **Read-only:** nothing in the dialog can be edited, and items are not tappable.

---

## Data Model

### Existing data read

Already loaded by the Overview for the Daily Sales block; no additional queries.

- `device_transactions`: `date`, `status`, `userLocation`, `transactionType`, `finalPrice`, `manufacturer`, `model`, `ram`, `storage`, `color`, `time`, and the downpayment amount inside the Home Credit, Skyro, Salmon or In-House payment details.
- `accessory_transactions`: `date`, `status`, `userLocation`, `transactionType`, `finalPrice`, `accessoryName`, `time`, and the downpayment amount inside the Home Credit, Skyro, Salmon or In-House payment details.

`time` is used only to order the items; it is not displayed.

### New or modified data

None. No new collections, fields or indexes.

---

## Firestore Cost Summary

| | Before | After |
|---|---|---|
| Reads when opening the dialog | n/a | 0 |
| Writes | 0 | 0 |

For today, the Overview already holds the day's transactions live. For a past date, the transactions fetched when that date was picked are kept so the dialog can reuse them.

---

## Edge Cases and Error Handling

- **No sales that day:** the summary shows zero counts and ₱0.00 for all three lines. The dialog opens on the Device tab, which reads "No device sales"; the Accessory tab reads "No accessory sales".
- **Only devices or only accessories sold:** the dialog opens on the kind that has sales. The other tab shows its "No … sales" message, and its summary line shows 0 and ₱0.00.
- **Daily Sales loading or failed:** the long press is ignored. The existing error row and Retry are unchanged.
- **Past date selected:** the title shows that date and the dialog shows that date's sales.
- **Past date that failed to load:** the long press does nothing until Retry succeeds, since no sales are held for that date.
- **Today's sales change while the dialog is open:** the dialog keeps the figures from the moment it was opened. Reopening it shows the current figures.
- **Many sales:** the list scrolls within the dialog; the title, summary and toggle stay visible. The dialog opens at the earliest sale, so the most recent ones are reached by scrolling down.
- **Switching tabs:** the dialog may change height when the two tabs have different numbers of items.
- **Missing item details:** a device with no manufacturer or model recorded shows "Unknown device"; an accessory with no name shows "Unnamed accessory". Missing RAM, storage or colour are simply left out.
- **Missing time of sale:** the item is placed before the timed ones and numbered accordingly.
- **Long item names:** the name wraps to a second line or is shortened so the amount and the indicator stay visible.
- **Block collapsed:** the long press works on the header whether the Daily Sales block is expanded or collapsed.
- **Offline:** the dialog works from the already loaded data if Daily Sales is showing figures.

---

## Decision Log

How the open questions from the first draft of this spec were settled, and what changed after trying the first build on a device (1 December 2026).

| Question or change | Outcome |
|---|---|
| Group the list or show one list by time? | First answer: one list by time. Later replaced by a Device / Accessory toggle, each tab in time order. |
| Most recent sale on top or at the bottom? | At the bottom. |
| Mark each item as Device or Accessory? | First answer: yes, a tag on each item. Dropped once the toggle was added, since the toggle states the kind. |
| Show the payment source on Cash sales? | No. Treat them as Cash. |
| Show the downpayment on financed sales? | Yes, including ₱0.00. Balance not shown. |
| Repeat the payment type split in the summary? | No. Keep to three lines. |
| Long press on the header only? | No. The expanded block works too. |
| Show the time of sale? | First build showed it. Replaced by an order number. |
| Where does the date go? | First build showed it on its own row under the title. Moved into the title, which is now centred. The "(Today)" marker was dropped with the row. |
| Summary heading and colours | Added a "Transaction Summary" heading; labels colour coded and amounts made bold to match the End of Day summary. |

## Open Questions

None.
