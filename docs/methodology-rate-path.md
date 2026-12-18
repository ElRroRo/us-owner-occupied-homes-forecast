# Treasury and mortgage rate path: methodology

Code: `src/mortgage_path.py`. Output: `data/processed/mortgage_rate_path.csv` (base, annual),
`mortgage_rate_path_monthly.csv`, the FOMC-dots alternative in `mortgage_rate_path_dots*.csv`, and the Kim-Wright
decomposition in `kim_wright_expected_rates.csv`. Console output: `data/processed/mortgage_path_run.log`.

The homes model needs a 30-year mortgage rate for every year to 2035. Rather than assume one, the path is built
from what the Treasury market prices today. Yields are as of 15-Dec-2026; the Kim-Wright fit is of 11-Dec-2026.
The same build also produces a 10-year Treasury path, which the homes model does not use.

## Step 1. Expected one-year rates from the market

The Kim-Wright model (Federal Reserve Board; FRED `THREEFYn` and `THREEFYTPn`, n = 1 to 10) splits each
zero-coupon Treasury yield into the expected average short rate over the next n years, `a(n)`, and a term
premium:

`a(n) = fitted zero-coupon yield(n) - term premium(n)`

The expected one-year rate in year n is the forward implied by successive averages:

`y(n) = n * a(n) - (n - 1) * a(n - 1)`

| Year from now | Fitted yield % | Term premium (pp) | Expected average short rate a(n) % | Expected 1-year rate y(n) % |
|---|---|---|---|---|
| 1 | 4.59 | 0.27 | 4.32 | 4.32 |
| 2 | 4.70 | 0.40 | 4.30 | 4.28 |
| 3 | 4.72 | 0.47 | 4.26 | 4.16 |
| 4 | 4.72 | 0.51 | 4.21 | 4.07 |
| 5 | 4.72 | 0.55 | 4.17 | 4.01 |
| 6 | 4.74 | 0.60 | 4.14 | 3.98 |
| 7 | 4.77 | 0.66 | 4.11 | 3.97 |
| 8 | 4.81 | 0.72 | 4.10 | 3.98 |
| 9 | 4.87 | 0.78 | 4.09 | 3.99 |
| 10 | 4.92 | 0.85 | 4.08 | 4.00 |

After year 10 the expected one-year rate is held at the year-10 value (4.00%). Monthly, each 12-month block from
today carries that year's expected rate.

## Step 2. Treasury yields: compounded expectations plus a maturity premium

In any month, the n-year Treasury yield is the compounded average of the next n expected one-year rates plus a
maturity premium:

`Treasury(n) = [(1 + y1)(1 + y2)...(1 + yn)]^(1/n) - 1 + MP(n)`, with n = 30 and n = 10.

Each premium is backed out today, as the actual yield minus today's compounded expectation, and then held
constant:

| | Actual yield, 15-Dec-2026 | Compounded expectation | Maturity premium |
|---|---|---|---|
| 30-year | 5.24% | 4.02% | 1.22pp |
| 10-year | 4.84% | 4.08% | 0.76pp |

Kim-Wright's own 10-year term premium is 0.85pp, close to the 0.76pp backed out here.

Each path therefore starts exactly at today's yield and then rolls: as the window moves forward, near-term years
drop out and more long-run years come in. Long run: 30-year = 4.00 + 1.22 = 5.21%; 10-year = 4.00 + 0.76 = 4.76%.

Cross-check on the long end (`curve_slope_check()`): the 30-20 year slope is -0.3bp per year of maturity against
a 30-year median of +0.3, and the 20-10 slope 4.3 against 4.6. The long end is slightly flatter than usual, so
nothing points to an unusually steep curve inflating the premium.

## Step 3. Mortgage rate

`30-year mortgage rate = 30-year Treasury + 1.32pp`

1.32pp is the median weekly spread between the Freddie Mac PMMS 30-year fixed rate and the 30-year Treasury
(FRED graph `MORTGAGE30US - DGS30`), February 1977 to September 2026: 2,581 weeks, mean 1.44, latest 1.56. Using
the median rather than today's spread takes about 0.24pp off the mortgage rate from the start; it assumes the
spread returns to normal.

## Step 4. The current year

2026 is mostly history. Each 2026 value is the actual year-to-date average (49 weeks of PMMS to 10-Dec-2026:
6.60%) blended with the path for the remaining weeks (6.56%), giving 6.60%. The homes model receives the
rest-of-year value separately, so flat-rate scenarios can be applied to the remaining weeks only.

## Result

| Year | Expected short rate (year average) % | 30y: compounded expectation % | 30y Treasury % | 10y: compounded expectation % | 10y Treasury % | 30y mortgage % |
|---|---|---|---|---|---|---|
| 2026 | 3.74 | 4.02 | 5.10 | 4.08 | 4.60 | 6.60 |
| 2027 | 4.32 | 4.02 | 5.23 | 4.06 | 4.82 | 6.55 |
| 2028 | 4.27 | 4.01 | 5.22 | 4.03 | 4.79 | 6.54 |
| 2029 | 4.16 | 4.00 | 5.22 | 4.01 | 4.77 | 6.54 |
| 2030 | 4.06 | 4.00 | 5.21 | 4.00 | 4.76 | 6.53 |
| 2031 | 4.01 | 4.00 | 5.21 | 3.99 | 4.76 | 6.53 |
| 2032-35 | 3.98-3.99 | 4.00 | 5.21 | 3.99-4.00 | 4.76 | 6.53 |

2026 columns for the Treasuries and the mortgage rate are year averages including the actual year to date.

## The FOMC dots alternative

The same build, with the expected short rates taken from the Fed instead of the market: today's effective fed
funds rate (4.14%) moves in straight lines to the FOMC median dots of 9-Dec-2026 at each year-end (4.1% for 2026,
4.6% for 2027, 4.1% for 2028, 3.6% for 2029) and to the longer-run dot (3.4%) by end-2030, flat after. y1 is the
average of that monthly path over the next 12 months, y2 over the 12 after, and so on.

| Year | 30y: market % | 30y: dots % | 10y: market % | 10y: dots % | Mortgage: market % | Mortgage: dots % |
|---|---|---|---|---|---|---|
| 2027 | 5.23 | 5.22 | 4.82 | 4.79 | 6.55 | 6.54 |
| 2029 | 5.22 | 5.17 | 4.77 | 4.62 | 6.54 | 6.49 |
| 2031 on | 5.21 | 5.16 | 4.76 | 4.59 | 6.53 | 6.48 |

**Why the market path is the base.** From year 5 on, the dots' expected rates sit about 0.6pp below the market's,
mostly the 3.4% longer-run dot against about 4.0% priced. Backed out of today's yields, that gap ends up inside the
"premium": 1.76pp at 30 years and 1.19pp at 10 years, well above Kim-Wright's 0.85pp term premium. The market path
keeps expectations and premium consistent with each other; the dots path is kept as a scenario. For the homes
forecast the difference is small (88.91m vs 88.95m in 2031).

## Limits

- The maturity premium is held at today's level. A fall in term premia would lower the whole path.
- The mortgage spread is assumed to return to its long-run median at once.
- Kim-Wright is a model estimate of expectations, not a survey; it is refitted daily and moves with the market.
