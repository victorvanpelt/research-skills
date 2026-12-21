# Silent traps in analysis code

A checklist for writing and checking the script. Each line is a way code runs without
an error and still gives a wrong number. Check the script against every general line and
every line for its language. There is no SPSS list; for SPSS, use the general lines.

## General

- Start: set a seed before every random step, start from a clean state, name each package
  and its version, and use paths relative to the project folder.
- Merges: count rows before and after every merge, check that the key is unique where it
  should be, and print the number of unmatched rows.
- Missing values: state the rule, and check that every filter and model keeps or drops
  them as the comment says. A model that drops rows silently makes N differ between
  tables.
- Variables: check sign, scale, and denominator; guard against division by zero and the
  log of zero; reverse-code items before averaging them.
- Labels: the treatment indicator matches its label, and the reference category is the one
  the text names.
- Standard errors: the type the table note claims is the type the command computes, and
  the cluster level is stated.
- Output: every table is written from the model it names, after that model ran.
- Errors: no line hides an error (Stata `capture`, R `try()`, Python `except: pass`).

## Stata

- A missing value is larger than every number: `drop if x > 5` drops missing values and
  `keep if x > 5` keeps them.
- `merge m:m` pairs rows by order; it does not make all pairs (`joinby` does).
- `sort` does not keep the order of ties; sort on a unique key before `_n` or first-row
  steps.
- `gen` makes a float: IDs above 16,777,216 lose precision; use `double`.
- `egen rowmean()` ignores missing items; `(a+b+c)/3` does not.
- `destring, force` turns every non-number into missing without a message.
- A misspelled local or global expands to nothing, so a control list can vanish.
- `regress ..., r` gives HC1; `xtreg, fe vce(robust)` clusters by the panel variable.
- `reghdfe` drops singletons, so its N is below the data's N.
- `esttab` prints every stored estimate unless `eststo clear` runs first.
- A categorical code without `i.` enters as a continuous variable.
- Under `#delimit ;`, a `*` comment runs to the next `;` and can swallow a command; use
  `/* */`.

## R

- `merge()` is an inner join by default; `left_join()` multiplies rows on a non-unique
  key.
- `lm()` and `glm()` drop rows with NA silently.
- `df[df$x > 0, ]` returns rows of NA where `x` is NA.
- `as.numeric()` on a factor returns the level codes.
- The base level of a factor is the first in alphabetical order.
- `rowMeans()` gives NA for a row with any NA unless `na.rm = TRUE`.
- `summary(lm)` standard errors are not robust; `sandwich::vcovHC()` defaults to HC3, not
  HC1.
- `fixest::feols()` clustered by the first fixed effect by default before version 0.13.0
  and gives iid standard errors since; always set `vcov`.
- `sample()` gives other draws for the same seed before and after R 3.6.0.

## Python

- pandas `merge()` is an inner join by default; `validate=` and `indicator=True` show key
  problems.
- A comparison with NaN is False; `groupby()` drops NaN keys.
- `df[mask]["col"] = v` changes a copy and the change is lost; use `df.loc[mask, "col"] =
  v`.
- `read_csv()` reads `00123` as 123; read ID columns as text.
- `pd.to_numeric(errors="coerce")` turns text into NaN without a message.
- statsmodels standard errors are not robust by default (`cov_type="HC1"` matches Stata `,
  r`); `sm.OLS` adds no constant.
- `np.random.seed()` does not seed `default_rng()` or `random`.
