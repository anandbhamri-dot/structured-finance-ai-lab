# CLO Indenture Interpreter

**[Open the live tool](https://anandbhamri-dot.github.io/structured-finance-ai-lab/clo-indenture-interpreter/)**

**Demo (1 min 42 s)**

https://github.com/user-attachments/assets/d0a3af92-6e9f-4b16-9b63-47679bc84a5d

![Example CLO I on its April 2009 Payment Date: the Class E OC test fails and the indenture diverts interest to pay down Class E](docs/waterfall.png)

Reads a CLO indenture or offering memorandum in the browser, turns it into a rules model, and runs the Payment Date waterfall and every collateral test with the working behind each figure. It ties the results out to a trustee report and projects the deal to maturity under credit scenarios. A single HTML file; nothing is uploaded anywhere.

It ships with two fictional deals, each with a sample document, so everything can be tried without a real one: **Example CLO I**, a 2007-vintage US deal with its indenture, and **Example Euro CLO I DAC**, a European CLO 2.0 with its offering circular. The full working for any Payment Date can be exported to Excel, with live formulas.

## What it does

**Runs a Payment Date.** The interest, principal and post-acceleration waterfalls run clause by clause, in the indenture's own order. Every Due, Paid and Cash-left figure opens its working: the inputs, the formula and the arithmetic to the cent, with the clause it comes from.

**Cites the indenture as printed.** Each step keeps the letter the indenture's clauses cite each other by, such as (A) or (B), and its Indenture section column shows the number the document prints. That is "Section 11.1(a)(i)(A)" in a lettered indenture, "Condition 3(c)(i)(A)" in an offering circular, or "11.1.1.1. › 1.1.1.2.1.1." in a filing printed to PDF with outline numbers. With the document attached, each step shows the clause in the document's own words, as printed. The CSV and the Excel export carry the same section numbers and wording.

![The working behind a figure: the Class A/B coverage cure, with its clause and the cash available](docs/working.png)

The engine covers:

- **Coverage tests**: OC and IC, measured before payments and pro forma after cures. Each cure solves for the smallest sequential paydown that passes both tests.
- **Haircuts**: Principal Collateral Value with the defaulted, discount-obligation and CCC-excess haircuts.
- **Diversion**: the interest reinvestment (diversion) test and the Event of Default par test.
- **Fees**: the Administrative Expense Cap as the indenture states it, worked step by step. It is a percentage a year of the Fee Basis Amount or the collateral, plus an amount a year. Each part is prorated as the definition says (actual days over 360, 30/360, or a year divided by the Payment Dates), and cap left unused on the preceding Payment Dates is carried forward. The engine also covers senior and subordinated management fees with deferral, and the incentive fee behind its IRR hurdle. Where the indenture multiplies the fees by the share of the equity not held by the manager's affiliates (as Carlyle's does, for Preferred Interests not held by the Carlyle Holders), the reader finds it and the amount is entered on Manual inputs.
- **Payment Dates and periods**: the first period runs from the Closing Date, so it can be long (178 days for a deal that closed in October and first pays in April). After that, interest, fees and the cap accrue between the dates the deal actually pays. Where the indenture says a Payment Date that is not a Business Day moves to the next one, weekend and bank-holiday dates move (New York holidays, or TARGET for euro deals), and 30/360 still counts from the nominal dates.
- **Quality and concentration**: collateral quality tests (WARF matrix, spreads, coupon, WAL, diversity, recovery rates) and concentration limits.
- **Inputs**: manual amounts (trustee fees, legal costs, hedge payments) can be tagged to any waterfall step. An amount can be a formula.

**Shows every test's numerator and denominator.** Each one links to the calculation and to the loans behind it. For example, a second lien limit lists the second lien loans with their par, price and rating.

![Coverage tests with linked numerators and denominators, the Principal Collateral Value bridge, and the diversion and Event of Default tests](docs/tests.png)

**Adjusts any test to the deal's own definition.** Every coverage, quality and Portfolio Profile test has an **Adjust** link. It opens a panel where you can:

- **Leave loans out of the numerator or the denominator.** Defaulted, CCC, discount, cov-lite and PIK loans take one click. Any other field takes a condition, such as `country <> "US"`, `price < 80`, a column from your tape or one of your loan calculations.
- **Set the numerator to a field and a value.** Pick a field, then one of its values from a list with a count of loans for each. For example, `industry` is Healthcare, or `asset_type` is 2L. The test then counts only those loans, in place of the clause's own test. Several conditions must all hold.
- **Add tests of your own.** A test can be the share of loans that meet conditions you set, or the largest single value of any field, such as the largest country. Each has a limit you enter, as a maximum or a minimum.

The panel shows the test as the indenture reads it and as you adjusted it, and each condition says how many loans it catches. Changes apply at once. The working behind the numerator and the denominator lists the loans left out.

Loans left out of a coverage test's numerator come off at their carrying value, for that test only. The waterfall's cures and diversions, and the projection, then follow your version of the test. Adjustments and your own tests are saved per deal, and travel with the Calculations JSON export.

![Adjusting a Portfolio Profile Test: defaulted and CCC loans out of the numerator, defaulted loans out of the denominator](docs/adjust.png)

**Reads a new deal without a model.** Drop in a PDF, or an indenture saved from SEC EDGAR. Text rules read the deal terms, each with the page it came from:

- the notes table, the key dates and the fees;
- the OC and IC triggers, the diversion test and the Event of Default test;
- every clause of the Priority of Payments, matched to an engine step;
- quality test limits and concentration limits.

Anything not found, or filled with a standard value, is listed for review. It runs in milliseconds.

![The reader on the sample indenture: 42 of 42 waterfall clauses matched, each value with its page](docs/reader.png)

**Corrects what the interpreter gets wrong.** Where a figure is not worked out the way the indenture says, the **Calculations** tab lets you write your own as a formula. A calculation can replace any figure the run takes in, and everything that uses it then uses yours:

- **Tests**: each OC and IC trigger, the Interest Reinvestment Test trigger and the Event of Default trigger.
- **Notes**: each class's principal and deferred interest before the Payment Date, its interest rate, and its interest due.
- **Fees**: the Fee Basis Amount, each management fee's rate and amount due, the incentive fee hurdle, the Administrative Expenses and the Administrative Expense Cap.
- **Collateral and cash**: Principal Collateral Value, or its Defaulted, Discount and CCC haircuts one by one; the Interest Proceeds and Principal Proceeds.
- **The period and the deal**: the index rate, the days in the period, whether the date is in the Reinvestment Period, the Payment Dates a year, the Target Par Amount, the equity's balance, and the deal's dates (Closing Date, First Payment Date, Effective Date, end of the Reinvestment and Non-Call Periods, Stated Maturity).
- **Loans**: a loan's par, price, spread, default flag, Moody's rating or S&P rating.

The ratios themselves are results, so they are not replaced: replace what goes into them. The working shows the interpreter's figure and yours side by side, and a value that cannot fit is refused with the reason (a date for a date, 1 or 0 for the Reinvestment Period, 1, 2, 4 or 12 Payment Dates a year). The replacement applies to a copy of the deal for that run; the deal itself is unchanged.

There are two kinds of calculation:

- A **deal figure** is one number per Payment Date. For example, a `Fee_Basis_Amount_2` that counts Defaulted Obligations at their carrying value: `SUM(par, NOT defaulted) + SUM(oc_balance, defaulted) + Principal_Proceeds`.
- A **loan column** is worked out for every loan. For example, `IFBLANK(principal_balance, par)` puts the tape's Principal Balance column in place of par. Any column on an uploaded tape can be used by name.

Formulas can use the interpreter's own figures for the Payment Date, and each other. The built-in figures include:

- **Collateral and cash**: `Aggregate_Principal_Balance`, `Principal_Collateral_Value`, the haircuts, `Interest_Proceeds`, `Principal_Proceeds`.
- **Notes and tests**: each class's balance, rate and interest due, and each test's ratio and trigger.
- **Fees**: the fee basis, each fee due, and each fee's rate on the Payment Date, so `Fee_Basis_Amount_2 * Senior_Management_Fee_Rate% * Day_Count_Fraction` works the senior fee out again.
- **Dates and deal terms**: `Payment_Date`, `First_Payment_Date`, `Closing_Date`, `Reinvestment_Period_End_Date`, `Non_Call_Period_End_Date`, `Stated_Maturity_Date`, `Target_Par_Amount`.

Formulas support arithmetic, percentages, comparisons, `IF`, `MIN`, `MAX` and `ROUND`, and sums and averages over loans with a condition. Date functions such as `DAYS`, `YEARS` and `EDATE` work on the deal's dates and on the tape's maturity and default dates. Typing part of a name lists every name that matches, with its current value, and Enter puts the chosen one in. Each value opens its working, and the working lists the loans behind every sum. A Manual inputs amount that starts with `=` is a formula too, such as `=ROUND(Fee_Basis_Amount_2 * 0.02% * Day_Count_Fraction, 2)`.

![Typing "Cla" in a formula lists the class figures, with today's values](docs/suggestions.png)

**Groups** hold the steps of a longer calculation under one name, such as Principal Balance or Moody's rating. Each step can use the ones before it, and the last can replace the tape's figure. A group can be renamed, reordered, switched on and off, or hidden as a whole. Its working shows every step side by side for each loan, with the loans the final step changes listed first. Rating functions (`SP_TO_MOODYS`, `MOODYS_TO_SP`, `NOTCH`, `RATING_RANK`, `RATING_FACTOR`) cover rating calculations, for example a Moody's rating one notch below the S&P equivalent where a loan has none.

![A group of three steps that ends in a Principal Balance used in place of par](docs/groups.png)

Calculations are saved per deal and can be exported and imported as JSON. The projection applies replacements of triggers, fees and fee rates, rates and interest due, haircuts, the cap and the collateral value on every projected date. It keeps its own index curve, balances, days and dates, and applies loan columns to its starting tape.

![The Calculations tab: a Fee Basis Amount worked out a different way, and the tape's Principal Balance in place of par](docs/calculations.png)

**Reads a deal from several documents.** Where a deal's terms are spread over more than one document, add them all to one reading. That might be the indenture, the collateral management agreement that sets the fees, and any supplemental indentures. The documents are read in the order listed, so where two give the same term the first is normally used; an amendment goes above the document it amends. Every page reference names its document, and values you entered for one document still apply when another is added. The page includes a fictional supplemental indenture that amends two quality tests in the sample indenture.

![The sample indenture read together with its supplemental indenture: the amended spread test comes from the supplement](docs/documents.png)

**Learns from you.** Where the reader misses something, **Teach the reader** lets you point it to the right place. You can give the term the deal uses, the words printed before the value, how to treat a clause, or which tape test a concentration limit is. Each lesson is tried first on every document read after it, and "Try on this document" previews what it would change. Lessons can be exported and imported to share them. A value entered for one document stays with that document.

**When the notes table cannot be read.** Everything else in the deal (the coverage tests, the cures, the waterfall clauses) is read against the notes, so a notes table the reader cannot match would leave most of the deal unread. The reader now says why, for example "the table on p. 91 has 10 amounts but 11 names (…)". It then opens **Enter the notes**: one line per class (name | amount | spread, *fixed* and the rate for a fixed-rate class, *deferrable* where it applies, and the equity last with no rate). It reads the rest of the deal again at once and keeps the entry for that document only. The same box corrects a table that was read wrongly.

![Teaching the reader: entering a WARF limit the indenture only gives as a matrix](docs/teach.png)

**Ties out to a trustee report.** The Tie-out tab lists about 60 figures a trustee report prints for a Payment Date: collections, Principal Collateral Value, every coverage ratio, quality metrics, each waterfall step, and each class's interest, principal and balance. Enter or import the report's figures and each difference is shown against a tolerance. The page includes sample trustee figures for April 2009, with three deliberate differences.

![Trustee tie-out: 61 of 64 figures tie; interest proceeds differ by $1,250](docs/tieout.png)

**Handles European CLOs.** The second built-in deal, Example Euro CLO I DAC, is a fictional European CLO 2.0 with three scenarios: Euribor below zero in 2019, the 2020 downgrades, and an amortising deal in 2023. The engine covers what differs in a European deal:

- **Euros and Euribor**: amounts are shown in euros. The notes' Euribor is floored at zero. Loans earn the greater of Euribor and their own floor, or negative Euribor if they have none.
- **Class X notes**: repaid in scheduled instalments from Interest Proceeds, pro rata with Class A interest. They are left out of the Par Value Tests but counted in the Interest Coverage Tests. An instalment that interest cannot pay is picked up from principal.
- **Moody's and Fitch CCC**: the Caa and CCC buckets are measured by each agency against its own 7.5% limit, and the larger excess is carried at market value. Fitch ratings come from the tape, or from the Moody's rating where a loan has none.
- **European terms**: Par Value Tests, the Reinvestment Par Value Test and the Senior Expenses Cap. Defaulted Obligations are carried at the lower of market value and the Moody's Recovery Rate. The lettered Portfolio Profile Tests include Non-Euro Obligations and obligors outside the euro area.
- **The reader** reads European wording: "per cent.", EUR amounts, the Issue Date and Maturity Date, a Class X Principal Amortisation Amount, and Priorities of Payments that refer to "paragraphs (A) to (G)". On the sample offering circular it reproduces the built-in deal.

![Example Euro CLO I in July 2020: both CCC buckets are over 7.5% and the Reinvestment Par Value Test diverts interest to buy collateral](docs/european.png)

**Exports the full working to Excel.** **Export working to Excel** saves a workbook for the Payment Date, with these sheets: Summary, Inputs, Notes, Waterfall, Coverage tests, Quality tests, Portfolio profile tests, Collateral, Manual inputs, Calculations and Working.

- **Live formulas**: where a figure follows from others by arithmetic, the cell is a formula over the cells it comes from. That covers note interest (balance × rate × day count), cash before and after each step, payments that are the lesser of due and cash, Principal Collateral Value from the Collateral sheet, every OC and IC ratio, WARF, WAL, the recovery and spread averages, and each Portfolio Profile Test from the loans flagged on the Collateral sheet.
- **Checks**: each formula sits beside the interpreter's own figure and their difference. The Summary lists about 85 of them and says whether they all tie.
- **Inputs**: change the index rate or the proceeds on the Inputs sheet and the formulas follow.
- **Working**: figures the interpreter solves, such as cures, diversions and haircuts, stay values. The Working sheet repeats every line of working the page shows, so the arithmetic behind them is there too.

**Projects the deal to maturity.** The Projection tab runs the same engine on every future Payment Date, so cures, diversions, fee deferrals and the incentive fee behave as the indenture says.

- **Collateral**: each loan on the tape defaults and prepays at annual rates (CDR, CPR). Defaulted par is recovered after a lag, and loans repay at maturity.
- **Reinvestment**: principal reinvested during the Reinvestment Period buys new loans at a chosen spread, price and term.
- **Scenarios**: Base, Stress and Severe run side by side, with class WAL, losses, equity distributions and equity IRR, plus a cash flow table and chart for each.
- **Calls**: an optional call or the final maturity sells the remaining collateral.

![Projection under the Stress scenario: note balances and performing collateral by Payment Date](docs/projection.png)

## Try it

1. Open the live tool. Example CLO I is loaded on its April 2009 Payment Date, a credit-stress scenario. **Deal → Example Euro CLO I** switches to the European deal.
2. Select any figure in the waterfall to see its working.
3. **Tests → Adjust**, next to any test, leaves loans out of its numerator or denominator, or sets its numerator to a field and a value. **Add a test of your own** is under the Portfolio Profile Test.
4. **Calculations → Add an example** adds a Fee Basis Amount worked out a different way, or the tape's Principal Balance in place of par. In a formula box, type part of a name, such as `Cla`, to pick from the names that match.
5. **Indenture rules → Try the sample indenture** reads the fictional indenture in `sample_inputs/`. **Add the sample supplemental indenture** then reads it together with an amendment.
6. **Tie-out → Try the sample trustee figures**, then **Projection → Run the projection**.
7. **Export working to Excel** saves the workbook for the Payment Date on screen.
8. **Indenture rules → Try the European sample** reads the fictional offering circular for Example Euro CLO I.
9. Any CLO indenture filed on SEC EDGAR (often an exhibit to a BDC's 8-K or 10-Q) can be dropped in the same way. Offering memoranda in PDF work too.

Sample files in `sample_inputs/`:

| File | What it is |
|---|---|
| `example-clo-indenture.txt` | Fictional indenture for Example CLO I, written for this project |
| `example-clo-supplemental-indenture.txt` | Fictional supplemental indenture that amends two of its quality tests |
| `example-euro-clo-offering-circular.txt` | Fictional offering circular for Example Euro CLO I DAC, a European CLO 2.0, written for this project |
| `example-tape-apr09.csv` | The loan tape for the April 2009 scenario (fictional obligors), with a Principal Balance column for the Calculations tab |
| `example-tieout-apr09.csv` | Sample trustee figures for the tie-out, with three deliberate differences |
| `example-lessons.json` | Example lessons to import into Teach the reader |

## Tested on real documents

The reader was checked on nine real deal documents, none of them in this repository. Seven are indentures, most of them public SEC filings; the two offering memoranda are not public:

| Document | Rated classes | Interest / principal / post-acceleration clauses | Not modelled | Coverage tests | Concentration limits | Items to review | Spec valid |
|---|---|---|---|---|---|---|---|
| A 2007 US CLO offering memorandum (private placement, PDF) | 5 | 19 / 10 / 13 | 0 | 4 + IRT + EoD | 17 | 1 | yes |
| A 2013 US CLO offering memorandum (PDF) | 6 | 25 / 11 / 19 | 0 | 5 + IRT + EoD | 15 | 6 | yes |
| [TICC CLO LLC, 2011 indenture](https://www.sec.gov/Archives/edgar/data/0001259429/000119312511219331/dex103.htm) | 1 | 8 / 10 / 7 | 0 | 1 + IRT + EoD | 17 | 7 | yes |
| [Barings BDC Static CLO 2019-I, 2019 indenture](https://www.sec.gov/Archives/edgar/data/1379785/000137978519000025/exhbiti101-cloindenture.htm) | 2 | 9 / 7 / 10 | 0 | 1 + EoD | none in deal | 6 | yes |
| [PennantPark CLO I, 2019 indenture](https://www.sec.gov/Archives/edgar/data/1504619/000119312519250688/d808045dex992.htm) | 8 | 14 / 15 / 18 | 0 | 3 + EoD | 14 | 3 | yes |
| [Barings Private Credit CLO 2026-1, 2026 indenture (SOFR)](https://www.sec.gov/Archives/edgar/data/1859919/000185991926000047/exhibit102-indenture.htm) | 3 | 13 / 11 / 13 | 0 | 2 + EoD | none in deal | 4 | yes |
| [Carlyle Direct Lending CLO 2024-1, 2024 indenture (SOFR), printed to PDF](https://www.sec.gov/Archives/edgar/data/1702510/000170251024000079/indenture-clo2024x1.htm) | 7 | 21 / 18 / 21 | 1 | 3 + IRT | 14 of 22 | 10 | yes |
| Venture 48 CLO, 2023 indenture (SOFR), PDF from EDGAR | 9 | 21 / 18 / 21 | 0 | 4 + IRT + EoD | 18 of 28 | 4 | yes |
| ADS CLO 2, 2025 indenture (SOFR), PDF | 4 | 20 / 17 / 17 | 0 | 3 + EoD | 17 of 20 | 3 standard tables | yes |

Venture 48's notes table puts a loan tranche beside the notes (Class A1 Loans, A1 Notes) and adds fixed-rate classes (AF, BF, CF) pari passu with the floating ones, printed a row per line. The fixed rates appear without the index, the word "Subordinated" appears again in the Type row, and those classes accrue on 30/360. Its principal priority reinvests during the Reinvestment Period and pays the Debt Payment Sequence after it in one clause, has "(reserved)" clauses, and pays junior interest from principal only once that class is the Controlling Class. The four items to enter are the matrix-based quality tests, which the manager elects. The remaining concentration limits are not tape tests (derived ratings, counterparty criteria, and structured finance and other exclusions).

ADS CLO 2 prints its triggers as two definitions, "Required Interest Coverage Ratio" and "Required Overcollateralization Ratio", each an introductory sentence, a header line and a row per level: "A-1/A-2 141.50 %", "B 119.10 %", "C 110.30 %". The tests keep those names: Class A-1/A-2, Class B and Class C, not the Class A/B convention some deals use. Its CCC haircut is the "Triple-C Excess" at market value, its Stated Maturity is printed "(Payment Date in) July 2037", and its principal clauses for Classes B and C apply "if the Class B Notes are or will become the Controlling Class". The last interest clause pays the Subordinated Notes with an aside about Contributions sent to a reserve account. Clauses at the manager's direction are entered by hand: a management fee whose deferral the manager rescinds and, on a refinancing Redemption Date, amounts kept in the accounts.

The TICC and PennantPark indentures were also read as PDFs printed from EDGAR, with the same results as their HTML filings. The Carlyle indenture was read as printed to PDF, where every list lost its letters: "(A) to the payment of taxes" comes out as "1.1.1.2.1.1. to the payment of taxes", and the concentration limits are numbered (1), (2) and so on. The reader turns the outline numbers back into the clause letters the document cites, and keeps the printed numbers and wording for display. Its notes table also has $0 columns (a loan class not yet drawn and notes issued only when holders reinvest), Preferred Interests as the equity, and a Stated Maturity left blank, which the reader estimates and lists for review. For the 2007 memorandum, a field-by-field check against a hand-built spec matched 84 of 84 fields, and 150 of 150 waterfall payments and OC ratios.

Since the waterfall is the focus, quality tests (WARF, spread, diversity and the like) and concentration limits are still read and shown, but no longer counted as items to check: they decide what the manager may buy, not what the deal pays. The counts in the table above were taken before that change and include them.

Reading these indentures also fixed the waterfall itself in four places. Venture 48's 12% equity hurdle sits inside clause (T), after a reserve deposit, and is now read as a hurdle. Its A1, A1N and AF classes are paid down pro rata as one group, as its Debt Payment Sequence says. Carlyle's and PennantPark's principal clauses that apply only while a class is the Controlling Class, or only on a Redemption Date, are now read with those conditions. TICC's Base Management Fee is paid pro rata with the Class A interest and, after acceleration, with its principal.

The items left to review are mostly of three kinds:

- **Fees set in the collateral management agreement**, not the indenture. Add the agreement to the reading as a second document. Where the indenture sets a fee at zero while a named manager serves, as TICC's does, the reader takes 0%.
- **Quality test limits the manager chooses.** Where the document prints the quality matrix, the reader takes the WARF limit from it at the portfolio's own spread and diversity, and the lowest row and column as the spread and diversity minimums, flagged for review. Limits set by a rating agency model, or by an option the manager elects, are entered with **Teach the reader**.
- **Concentration limits with no matching tape field**, such as limits on convertible features, derived ratings or tax jurisdictions.

## How it was checked

An automated suite runs on every change, with no network or documents needed:

- **Engine audit**: re-evaluates all 22,878 expressions shown in the working panels and checks 15,151 totals tie to the ledger. This includes runs where calculations replace the fee basis, collateral value, fees and par, and runs where they replace triggers, fee rates, a class's balance, rate and interest due, the haircuts, the cap, the index, the days and a date, runs with adjusted tests and tests of your own, a Payment Date moved off a weekend, fees paid on a share of the equity, and a fictional deal shaped like Venture 48 (a loan tranche and fixed-rate classes pari passu with floating ones, 30/360 on the fixed classes, pari passu classes paid down pro rata, and principal clauses that wait for the classes above), and a senior fee paid pro rata with the Class A interest and principal. The same audit runs on the specs read from the real indentures above, with no problems. The European deal is audited too: Euribor below and above zero, each Class X instalment, a short instalment, and the pro rata X and A post-acceleration paydown.
- **Calculations test**: the formula language, dates, ratings, groups, its error messages, and that each replacement reaches the engine, from triggers and dates to a class's balance, with values that cannot fit refused (104 checks).
- **Adjusted tests**: each adjusted figure is worked out again from the loans, independently of the engine's code (45 checks). The checks cover:
  - loans left out of numerators and denominators;
  - a field and a value as the numerator;
  - tests of your own;
  - a coverage test whose cure follows your version;
  - conditions with errors;
  - random sets of adjustments.
- **Layouts and wordings**: the sample indenture rewritten into the forms EDGAR filings and offering memoranda use, each of which must read back to the same deal (81 checks). It covers notes tables in every orientation, with the currency in the heading, footnote markers, a Type row, loan tranches, fixed-rate classes printed without the index, other equity names and suffixes such as A-1a. It also covers Payment Dates written as "January 18, April 18, …", a separate First Payment Date, and coverage triggers in lists, two-column tables, "equal to or greater than" sentences and tables after an introduction and a header line, with the tests keeping the names the document gives them. It also covers a Stated Maturity printed "(Payment Date in) July 2021" and the CCC haircut as a "Triple-C Excess". Fees are tested in basis points and "per annum" after the base, priorities numbered (1) or (i) instead of lettered, and notes entered by hand. A new document's form is added here first and the reader fixed against it.
- **Waterfall wordings**: each kind of priority clause written the ways real indentures write it, each of which must classify the same way (201 checks). It covers expenses with and without a cap, fees named every common way, interest for one class or several pro rata, deferred interest, coverage cures by class group and by sequence, the Interest Diversion and rating confirmation clauses, reinvestment and paydown in one clause, the Controlling Class and Redemption Date conditions, reserved clauses, a reserve or contribution before the equity, the incentive fee hurdle and split, and a fee paid pro rata with the senior notes.
- **Business Days**: weekend and holiday Payment Dates under the New York and TARGET calendars, following and modified following, and the length of each period between the dates paid (21 checks).
- **Golden-file regression**: compares the engine's results on the built-in scenarios with a stored file.
- **Reader test**: the reader on the sample indenture must reproduce the built-in deal spec (73 checks).
- **European reader test**: the reader on the sample offering circular must reproduce Example Euro CLO I, and the spec it reads must pay the same amounts on each European scenario (170 checks).
- **Reader on other forms**: the sample indenture rewritten as PDF text comes out (lines broken mid-phrase, the notes table a row per line), and in wordings taken from real indentures, still reads correctly. So does a filing printed to PDF with its list letters turned into outline numbers, whose clauses keep their printed numbers and wording; a notes table with $0 columns; an expense cap whose two parts are prorated differently; fees paid on a share of the equity; a modified-following Payment Date; a notes table printed a row per line with a loan tranche and fixed-rate classes; and principal clauses that reinvest and then pay down, are reserved, or wait for the classes above (68 checks).
- **Lessons test**: lessons carry from one document to the next and change nothing they were not aimed at.
- **Several documents**: an amendment listed first takes priority, fees moved to a separate agreement are found there, and pages name their document (20 checks).
- **Projection test**: par and note balances roll forward every period, losses rise from Base to Severe, and a par call repays every class, for both deals.
- **Excel export**: workbooks for every scenario of both deals, and for runs with calculations, adjusted tests, liquidation and stress, are well formed. Where LibreOffice is installed, they are also written with formulas only, recalculated by LibreOffice, and every check must tie.
- **Fuzz tests**: random and hostile lessons, random formulas, random test adjustments, and deleting any part of a deal spec, never break the reader or the engine.

Browser checks open the page at desktop and phone width and exercise every tab, the document reader and the downloads.

**Not yet tied out to a real trustee report.** Trustee reports are not public. The Tie-out tab is how to do it, and it is the next step before relying on the model for a live deal.

## How it is built

One HTML file with no dependencies and nothing to install: the engine, the document reader, the formula language, the projection and the Excel writer all run in the page. Documents and tapes you load are read in your browser and are not uploaded anywhere.

## Scope and limitations

A modelling and review tool, not a replacement for Intex or a trustee's system.

- **Matrix limits**: a printed spread-by-diversity WARF matrix is read; its recovery adjustment, other matrix layouts and the S&P CDO Monitor are entered by hand.
- **Standard values**: recovery tables and haircut terms the document does not state use standard values, and the reader lists them for review.
- **Interest Proceeds**: estimated from the loan tape unless entered.
- **Projection simplifications**:
  - Collateral is modelled at the loan level with flat annual default and prepayment rates and a flat index.
  - Reinvestment buys one generic loan per period.
  - Quality tests are reported but do not restrict reinvestment.
  - Administrative expenses are a fixed amount per date.
- **Calculations**: built-in figures in a formula are the interpreter's own for the Payment Date, worked out before any deal-level replacement. A replaced Fee Basis Amount does not change `Fee_Basis_Amount`; name your own calculation to use the replacement. Loan columns are worked out on the tape as uploaded.
- **Adjusted tests**:
  - A measure you adjust is used wherever the indenture uses it. For example, an adjusted Moody's recovery rate feeds the spread test's recovery modifier.
  - A coverage test's denominator is the notes, so only its numerator takes loan conditions.
  - The projection applies adjusted coverage tests on every date. Other adjusted tests do not change the cash, so it does not apply them.
  - A condition that uses a loan calculation sees it as worked out on the uploaded tape. A tape column in a condition shows any replacement.
- **Several documents**: the reader takes the first instance of most terms in the order the documents are listed. It does not interpret amending language such as "Section 1.1 is amended by deleting…"; it reads the restated definitions.
- **Not modelled**: combination notes, refinancing and reset, currency hedges for Non-Euro Obligations, and hedges beyond the amounts entered.
- **Fitch tests**: Fitch's WARF and recovery rate tests need Fitch's own tables and are entered by hand.
- **Excel export**: a figure the interpreter solves (a cure paydown, a diversion, a haircut, a test you adjusted) is a value in the workbook, not a formula; its working is on the Working sheet. The Diversity Score is a value.
- **Coverage so far**: the reader has been tested on real US CLO documents. European support is built and tested on the fictional European deal and its offering circular; it has not yet been tried on a real European offering circular.

## Data and licence

All built-in data is fictional: Example CLO I and Example Euro CLO I, their sample documents, the loan tapes and the trustee figures. Real deal documents read with the tool stay in the browser and are not part of this repository. Not investment advice.

© 2026 Anand Bhamri. All rights reserved; see `LICENSE`.

---
Made by **Anand Bhamri** · [anand.bhamri@gmail.com](mailto:anand.bhamri@gmail.com) · [GitHub](https://github.com/anandbhamri-dot)
