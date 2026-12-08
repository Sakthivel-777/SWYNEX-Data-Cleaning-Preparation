# Superstore Sales Dataset: Data Cleaning

**Dataset:** Sample - Superstore (public retail sales dataset)
**Tool used:** Microsoft Excel and Google Sheets (manual cleaning, no code)
**Raw data:** 9,994 rows × 21 columns
**Cleaned data:** 9,993 rows × 21 columns

## Files
| File | Description |
|---|---|
| `Sample - Superstore.csv` | Original raw file |
| `cleaned_Superstore.csv` | Cleaned dataset, ready for analysis |
| `README.md` | This file |

## Issues found and how I fixed them

| # | Check | What I found | Fix |
|---|---|---|---|
| 1 | Missing values | None | No action needed |
| 2 | Duplicate records | 1 exact duplicate row (everything the same except Row ID) | Data → Data cleanup → Remove duplicates, with the Row ID column unticked. Result: 1 row removed, 9,993 remain |
| 3 | Data type: Order Date, Ship Date | Stored as text (`m/d/yyyy`) | Rebuilt as real dates with `DATE`, `REGEXEXTRACT` and `VALUE`, pasted back as values, formatted `yyyy-mm-dd` |
| 4 | Postal Code | Some codes lost their leading zero (e.g. `5408` instead of `05408`) | Set column to Plain text and padded to 5 digits with `RIGHT("00000"&L2,5)` |
| 5 | Inconsistent text | Hidden non-breaking spaces and double spaces in Product Name | `TRIM(SUBSTITUTE(Q2,CHAR(160)," "))`, pasted back as values |
| 6 | Number precision | Sales and Profit had up to 4 decimal places | Rounded to 2 decimals with `ROUND` |

## Checks that passed (no change needed)
- Ship Mode, Segment, Region, Category, Sub-Category and State have consistent spellings.
- No Ship Date is earlier than its Order Date.

## Known issues left unchanged
- 32 Product IDs map to more than one Product Name. Fixing this needs the original product catalogue, so I left it as is.
- Postal code 92024 appears under two cities (San Diego and Encinitas).
- 1,870 rows have negative Profit, with a combined loss of 156,119.80. These are genuine negative-profit records, not data errors, so I retained them.

## Method
Imported the CSV into Excel and Google Sheets (used for some work)  with "Convert text to numbers, dates, and formulas" turned off so that dates and postal codes were not auto-changed. Each fix used a helper column; results were pasted back as values (Ctrl + Shift + V) and the helper column was deleted.
