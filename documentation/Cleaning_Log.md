# Data Cleaning Log

**Project:** Inside FY 2025–26 Exports: What Monthly Movements Reveal About Stability and Growth
**Course:** Introduction to Computer Applications (ICA), Group 4
**Notebook:** `data_cleaning.ipynb`
**Prepared by:** Muhammad Mohib (Analysis Lead, covering Data Lead)
**Libraries used:** pandas, numpy, matplotlib.pyplot only

---

## 1. Purpose

This log records what we did to the raw PBS export files, why we did it, and what each step produced. It lets anyone in the group (or the teacher) repeat the cleaning and check our numbers. The raw files in `data/raw/` were never edited or overwritten. All cleaned output is saved separately in `data/processed/`.

## 2. Input data

- 12 files named `Export_<Month>`: PBS "Statement showing exports of selected commodities", one per month from July 2025 to June 2026 (`data/raw/monthly_exports/`).
- Each file lists exports by commodity in Rs million and US$ thousand, with quantities, and compares the month with the previous month (revised) and with the same month last year.
- The 12 `Revised_Summary_*` files in `data/raw/revised_summaries/` were not needed for cleaning. The grand totals in the two file types agreed in the checks we ran.

## 3. Key terms

| Term | Meaning |
|---|---|
| **Row hierarchy** | The sheet is a tree: Grand total → Group (A Food, B Textile, C Petroleum & Coal, D Other Manufactures) → Item (for example 1.Rice) → Sub-line (for example a) Basmati). |
| **Leaf row** | A row with nothing beneath it, meaning the lowest level of its branch. Basmati and Others are leaf rows, and Rice is not, because it already contains them. Fish has no sub-lines, so Fish itself is a leaf row. Adding up only leaf rows (plus "All other items") gives the grand total with no double counting. |
| **Parent row** | A row that is the sum of rows beneath it: group rows, and items 1, 31, 33, 34, 38 and 39, which are split into sub-lines. |
| **Tier** | Our classification of each leaf row: Primary, Intermediate, Value-added or Unclassified. |
| **`cur`, `prev`, `ly`** | This month, the previous month (revised figure) and the same month last year. `mom` and `yoy` are the published % changes against the previous month and against last year. |

## 4. Cleaning steps

| Step | What we did | Why | Result |
|---|---|---|---|
| 1 | Imported pandas, numpy and matplotlib.pyplot. Read each of the 12 Excel files into its own table (`dp_july25` … `dp_june26`) with `header=None`. | The header is spread over several rows and row 0 is a report title, so pandas must not treat any row as column names. One variable per month stops later reads from overwriting earlier ones. | Shapes: July (101, 18), August (202, 18), January (203, 21), all others (203, 18). |
| 2 | Named the 18 columns ourselves and kept only rows 0–96 and columns 0–17 (`dc_july25` … `dc_june26`). | Row 96 is "ALL OTHER ITEMS", the last row of the monthly table in every file. Below it are notes and a cumulative July-to-month table we do not need. January has 3 extra columns that are not part of the table. | Every month is (97, 18). |
| 3 | Converted the 15 number columns to numbers (`errors="coerce"`), then kept only rows that have numbers in both the current-month Rs and US$ columns (`dr_july25` … `dr_june26`). | Items with no quantity have "-", which turns a column into text. "-" means not reported, so we left it as missing instead of 0. Title rows, header rows, blank rows and the page-break headers repeated mid-sheet have no numbers, so one rule removes them all. | Every month is (74, 18): 1 grand total, 4 groups, 46 items, 22 sub-lines, 1 "All other items". |
| 4 | Stripped extra spaces from the text, restored the split label of one row, filled the group letter down to every row (`section`), and added `month` and `m_no` (1 = July … 12 = June). | Group D's letter is stored as " D" (leading space). Item names have irregular spacing. In the sheet, "d) MACHINERY SPECIALIZED FOR" is on one row with no numbers and its numbers are on the next row under "PARTICULAR INDUSTRIES". "All other items" would wrongly inherit group D, so it is labelled `OTHER` and the grand total `TOTAL`. | `section` counts per month: A 15, B 14, C 5, D 38, TOTAL 1, OTHER 1. Item names and their order are identical in all 12 months. |
| 5 | Tagged each row's `level` (total, group, item, sub, other), marked parent items (`has_subs`) and leaf rows (`is_leaf`). Checked totals. | Groups, parents and sub-lines overlap, so adding every row would double count. | In all 12 months and in both Rs and US$: groups + "All other items" equal the grand total, and all leaf rows equal the grand total (gap 0.0). 63 leaf rows per month. |
| 6 | Stacked the 12 tables into one (`exports_all`). | One table lets us compare months directly using `month` and `m_no`. | (888, 24): 74 rows for each of the 12 months. |
| 7 | Added `item_no` (sub-lines inherit their parent's number) and `tier` using three lists of item numbers. | This is the primary versus value-added classification the research question needs. Item 38 is split by sub-line: fertilizer, plastic materials and other chemicals are Intermediate, pharmaceuticals are Value-added. Parent rows are marked "n/a" and later "Parent row". "All other items" is Unclassified. | July leaf rows: Value-added 29, Primary 22, Intermediate 11, Unclassified 1. Tier totals add exactly to the grand total in every month. |
| 8 | Saved `data/processed/exports_clean_all.csv` (all rows) and `data/processed/exports_clean_leaf.csv` (leaf rows only), then read both back. | The guide asks for the cleaned CSV. The leaf file is the one to use for calculations. "n/a" was renamed "Parent row" because pandas reads the text "n/a" as a missing value. | (888, 24) and (756, 24) with no tier values lost. Missing values remain only where expected: quantity columns for items reported in value only, and unit and item number for "All other items". |

## 5. Monthly grand totals (check against the PBS files)

| Month | Rs million | US$ thousand |
|---|---|---|
| July 2025 | 762,746 | 2,685,886 |
| August 2025 | 683,369 | 2,416,510 |
| September 2025 | 703,997 | 2,499,554 |
| October 2025 | 800,841 | 2,848,534 |
| November 2025 | 679,745 | 2,421,074 |
| December 2025 | 635,970 | 2,268,639 |
| January 2026 | 855,525 | 3,055,859 |
| February 2026 | 636,939 | 2,277,752 |
| March 2026 | 635,497 | 2,275,441 |
| April 2026 | 691,589 | 2,478,965 |
| May 2026 | 749,452 | 2,689,608 |
| June 2026 | 626,686 | 2,251,530 |

## 6. Decisions and assumptions

- **Classification is a draft.** It is set by three lists of item numbers in Cell 7. Debatable calls: cement, onyx, meat, petroleum products and "other food items". Changing a call means moving a number between lists and re-running the cell.
- **Primary versus value-added is the main comparison.** The Intermediate tier is tracked separately, and a robustness check will move it to each side.
- **"All other items" (about 6.8% of July exports) stays Unclassified.** It is kept in totals but out of the tier comparison.
- **Each month's figures come from its own file.** July uses the July file, August the August file, and so on. The previous-month (`prev`), same-month-last-year (`ly`) and published % change (`mom`, `yoy`) columns stay in the CSV files. The previous-month column is used only where no file exists for the previous month: June 2025, the baseline for July's growth, is taken from the July file's previous-month column (its total, Rs 701,091 million and US$ 2,477,352 thousand, matches the header of that file). The July file's own note says its June 2025 and July 2024 figures were revised by DRS (FBR) and received from PSW, so this one baseline comes from a different data vintage than the monthly figures. This must be stated on the poster.
- **Values only.** Quantities are in different units (tonnes, dozens, pairs), so they are never added together.
- **Currency:** US$ is the proposed main currency, with Rs as a cross-check (to be confirmed by the group).

## 7. Open items

- Confirm US$ as the main currency and the classification with the group.
- Add the analysis log below once the analysis notebook is done.

## 8. Use of GenAI

Claude (Anthropic) was used to explain the structure of the raw files, draft the classification, and guide us through the cleaning one cell at a time with explanations. Mohib ran every cell and checked the output against the data. [Group to review and edit this statement before submission.]

## 9. Analysis log

*To be added after `analysis.ipynb`: what each calculation or chart does, why we chose it, and what it showed.*
