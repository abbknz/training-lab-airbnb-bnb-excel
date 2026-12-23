# Manual: the training lab workbook, sheet by sheet

> **Practice only.** There is no guarantee that this file works or that it is correct. Do not use it for real tax returns.
> All the persons, places and bookings are invented (SPECIMEN). See the [README](README.md).

**One rule for the whole workbook: you type in the yellow cells. The white cells calculate by themselves. Grey means "not needed for you".**

| | Sheet | | Sheet |
|---|---|---|---|
| 1 | [Start](#1-start) | 8 | [Tax on Lodging](#8-tax-on-lodging) |
| 2 | [Rates](#2-rates) | 9 | [GST-QST](#9-gst-qst) |
| 3 | [Bookings](#3-bookings) | 10 | [Assets & CCA](#10-assets--cca) |
| 4 | [Payout Check](#4-payout-check) | 11 | [Co-owners](#11-co-owners) |
| 5 | [Expenses](#5-expenses) | 12 | [Year-End](#12-year-end) |
| 6 | [Rental Share](#6-rental-share) | 13 | [Dashboard](#13-dashboard) |
| 7 | [Compliance](#7-compliance) | 14 | [Checks](#14-checks) |

## Before you start

1. [Download the file](../../releases/latest/download/TRAINING-LAB-ONLY-Airbnb-BnB-2026.xlsx) and open it in Microsoft Excel. The check boxes need Excel for Microsoft 365.
2. If Excel shows a yellow bar at the top, the file is in Protected View. You can only read it there. To practise, click **Enable Editing**.
3. Save a copy with a new name. Practise in the copy.

**The example:** the host has two units. The Garden Room is a room in the host's home, open from April 1. The Lake Cottage is open all year, and a partner owns half of it. The host is not registered for GST and QST.

## 1. Start

Here you say what you rent and how you work. The other sheets follow your answers.

1. Tick the units that you use. You can have up to 3 units.
2. Answer the questions for each unit: the kind of place, the region, the partner, the dates.
3. Say where the guests come from, and who receives their money.
4. At the bottom, read "Your year at a glance". The income is $25,178.00. The net income is $2,727.10.

![The Start sheet in Microsoft Excel](images/01-start.png)

## 2. Rates

All the rates are here, in one place. Each rate has a name, for example `r_lodging`. The formulas use the name, not the number.

1. Read the rate, the official page and the date when it was read.
2. There is one column for each year. The column "Used now" takes the year that you typed on Start.
3. When a rate changes, you change it once, here. All the sheets follow.

**In short:** never type a tax rate inside a formula.

![The Rates sheet in Microsoft Excel](images/02-rates.png)

## 3. Bookings

One line is one booking. The example has 27 bookings.

1. Type the unit, the platform, the arrival, the departure and the price of the nights.
2. Type the other amounts in their own columns: cleaning, breakfast, parking, pet fee. They do not all have the same tax.
3. The columns on the right calculate the nights and the taxes. They also check the line.

![The Bookings sheet in Microsoft Excel](images/03-bookings.png)

## 4. Payout Check

Does the money in the bank match the report of the platform?

1. Type the date, the payout number and the amount of each bank deposit.
2. Excel compares three numbers: what we expect, what the platform says, and what the bank says.
3. In the example, all three are **$18,353.37**. The answer is **OK**.

![The Payout Check sheet in Microsoft Excel](images/04-payout-check.png)

## 5. Expenses

One line is one bill.

1. Type the date, the supplier, the kind of expense and the amount.
2. Choose the unit.
3. Choose **100% rental** or **Shared**. A shared expense is also for your own life, so only a part counts.
4. Look at the column "Is the line OK?". A bed is not an expense of one year. Excel says: write it in Assets & CCA.

![The Expenses sheet in Microsoft Excel](images/05-expenses.png)

## 6. Rental Share

Rental share = part of the space x part of the days. Excel uses it only for the shared expenses.

- Garden Room: 20% of the space x 75.3% of the days = **15.1%**
- Lake Cottage: 100% of the space x 87.7% of the days = **87.7%**

![The Rental Share sheet in Microsoft Excel](images/06-rental-share.png)

## 7. Compliance

This sheet is for your papers: the CITQ number, the insurance and the permits.

In the example, the CITQ number of the cottage finished on November 30, 2026. Excel shows a warning. There are 31 days without a permit, so **$1,444.67** of the expenses is not accepted.

![The Compliance sheet in Microsoft Excel](images/07-compliance.png)

## 8. Tax on Lodging

The tax on lodging is 3.5% of the price of the night. Excel calculates it for each quarter and each region.

For the year, the tax is $778.00. The platform pays $619.55. The host pays **$158.45**, because some guests book directly.

![The Tax on Lodging sheet in Microsoft Excel](images/08-tax-on-lodging.png)

## 9. GST-QST

First, the sheet looks at the $30,000 limit. It adds the sales of the last four quarters.
In the example, the sales are $23,004.00. There is still **$6,996** before the limit.

The rest of the sheet is grey, because this host is not registered. For a registered host, it calculates the regular method and the Quick Method, side by side.

![The GST-QST sheet in Microsoft Excel](images/09-gst-qst.png)

## 10. Assets & CCA

CCA means capital cost allowance. The cost of a big purchase becomes an expense in small parts, year after year.

1. Type the big purchases in section 1. Do not type the land.
2. Section 2 calculates the CCA of each class.
3. CCA of a rental cannot make a loss. Excel uses `MIN` and `MAX` for this rule.

![The Assets and CCA sheet in Microsoft Excel](images/10-assets-cca.png)

## 11. Co-owners

This sheet divides the income and the expenses between the partners. Each partner files a tax return.

In the example, each partner has 50% of the cottage. Before CCA, the part of each partner is **$2,726.97**. Then the host subtracts $344.93, a cost that only the host paid.

![The Co-owners sheet in Microsoft Excel](images/11-co-owners.png)

## 12. Year-End

This sheet puts the year together, line by line, for the forms of the two governments: TP-128 (Québec) and T776 (Canada). If you choose "Business" on Start, it uses TP-80 and T2125.

- Column A: the total expense
- Column B: your personal part
- Column C: the part for short stays

![The Year-End sheet in Microsoft Excel](images/12-year-end.png)

## 13. Dashboard

You type nothing here. You see the nights, the income, the expenses and the profit of each unit. Two charts show the year.

In the example, there are 160 nights with guests in 640 open days. This is **25%**.

![The Dashboard sheet in Microsoft Excel](images/13-dashboard.png)

## 14. Checks

- **Parts 1 to 9** calculate official examples of Revenu Québec and the Canada Revenue Agency again. The sheet says RIGHT for 33 of 33. One answer has a rounding difference of 1 cent.
- **Part 10** looks at your own file. In the example there is one open point: the CITQ number of the cottage is finished.

![The Checks sheet in Microsoft Excel](images/14-checks.png)

---

Pictures of Microsoft Excel are used with permission from Microsoft. This course is independent of Microsoft.
