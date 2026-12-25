# TRAINING LAB: Airbnb & B&B Taxes in Excel (Québec, Canada, 2026)

> **This is a training lab file. It is for practice only.**
> There is no guarantee that it works, that it is complete, or that it is correct.
> Do not use it for real tax returns, real money or real decisions.
> You use it at your own risk. The author accepts no responsibility for any result, error or loss.

I share this sample file to show my work and my skills in Excel. It is not a product and it is not for sale.

These are the files of the video course "Airbnb & B&B Taxes in Excel", from the series "Tax & Business with Excel". You can open them and follow the videos.

## [Download the finished file](../../releases/latest/download/TRAINING-LAB-ONLY-Airbnb-BnB-2026.xlsx)

It has an invented year inside, so you see how the file works.

## [Download the empty file](../../releases/latest/download/TRAINING-LAB-ONLY-Airbnb-BnB-2026-Empty.xlsx)

It is the same file, without the invented year. You type your own practice numbers.

The check boxes need Excel for Microsoft 365.

## [Read the manual, with a picture of every sheet](MANUAL.md)

[![The Start sheet of the training lab file in Microsoft Excel](images/01-start.png)](MANUAL.md)

## The project

A person in Québec rents a room and a cottage to visitors. Some guests come from Airbnb. Some guests book directly. At the end of the year, there are three taxes to understand:

1. the tax on lodging (3.5%);
2. the GST and the QST;
3. the income tax, for Québec and for Canada.

One Excel workbook follows the money from the booking to the lines of the tax forms.

- **Two ways to use it.** The easy way: you have the totals of the year, and you type only the totals on the sheet My Totals. The long way: you type each booking and each bill.
- **15 sheets**, connected with named cells. You type in the yellow cells only.
- **More than 16,000 formulas.** No macros.
- **A short rule and a link beside each part.** One click opens the official page.
- **All the rates are on one sheet**, with the official page and the date when it was read.
- **33 official examples** of Revenu Québec and the Canada Revenue Agency are calculated again on the sheet Checks. The file gives the official answer for all 33 (one of them has a rounding difference of 1 cent).
- **A dashboard** shows the nights, the income and the profit of each unit.

## How the money moves in the file

```mermaid
flowchart LR
  S[Start] --> T[My Totals]
  S --> B[Bookings]
  R[Rates] --> B
  T --> L
  T --> G
  T --> Y
  B --> P[Payout Check]
  B --> L[Tax on Lodging]
  B --> G[GST-QST]
  E[Expenses] --> Y[Year-End]
  H[Rental Share] --> E
  C[Compliance] --> Y
  A["Assets & CCA"] --> Y
  B --> Y
  B --> O[Co-owners]
  E --> O
  B --> D[Dashboard]
  Y --> D
  Y --> K[Checks]
```

## Videos

The course has 12 free videos on YouTube, in simple English. One new video comes out every day until January 4, 2027.

[Watch the course (YouTube playlist)](https://www.youtube.com/playlist?list=PLaSJW9JEHcLU)

| Video | Subject | Excel practice |
|---|---|---|
| 1 | The full map: 3 taxes, and the easy way | Sheet, cell, Name Box |
| 2 | Rental or business income? | Drop-down list, IF, OR, conditional formatting |
| 3 | All the tax rates in one place | XLOOKUP, the $ sign, names for cells, ROUND |
| 4 | Booking tracker, nights and dates | Table, dates, EDATE, data validation |
| 5 | Check the Airbnb payouts | CSV import, SUMIFS |
| 6 | Expenses and the rental share | Percentages, the $ sign, SUMIFS |
| 7 | CITQ number and lost expenses | Safe division, days left, IF inside IF |
| 8 | The 3.5% tax on lodging | ROUND, IFS, SUMIFS |
| 9 | GST, QST and the $30,000 limit | Four quarters that move, compare two methods |
| 10 | CCA, class 12 and co-owners | MIN, MAX |
| 11 | Form TP-128 and a dashboard | Links between sheets, column chart |
| 12 | Test the file, and start your own in five steps | ABS, IF, COUNTIF, Protect Sheet |

For video 5, you can also use the small practice file [payouts.csv](payouts.csv).

## Files

| File | What it is |
|---|---|
| `TRAINING-LAB-ONLY-Airbnb-BnB-2026.xlsx` | The finished workbook, with an invented year |
| `TRAINING-LAB-ONLY-Airbnb-BnB-2026-Empty.xlsx` | The same workbook, empty |
| `MANUAL.md` | The manual, sheet by sheet, with pictures |
| `payouts.csv` | A small invented list of payouts to practise the CSV import |
| `images` | The pictures of the manual |

## No advice, no warranty

- The file is given "as is", without any warranty, express or implied. See the [LICENSE](LICENSE) (MIT).
- It is not tax, legal or accounting advice. The author is not your accountant.
- The rates and rules are for tax year 2026. They were read in December 2026. Rules and rates change, and the file is not updated for you. For your own taxes, use the official websites of Revenu Québec and the Canada Revenue Agency, or ask a professional.
- No help or support is promised.
- All persons, places and bookings are fictional (SPECIMEN).
- This course is independent. It has no link with Airbnb, Vrbo, Booking.com, Microsoft, Revenu Québec, the CITQ or the Canada Revenue Agency. Their names belong to their owners.
- Pictures of Microsoft Excel are used with permission from Microsoft.
