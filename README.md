# What 95 Cars Really Cost Over 5 Years — Driveonomics True Cost Dataset (2026)

**By Billy Jones, founder of Driveonomics** · https://driveonomics.com

The sticker price is not what a car costs. This dataset shows the whole
five-year bill for 95 cars, trucks, SUVs and EVs sold in the United States:
what the car loses in value, insurance, fuel or electricity, maintenance,
and tax, fees and loan interest — added up, with nothing left out.

A $35,000 car does not cost $35,000. On Driveonomics' national-average
example it costs **$51,423 over five years, about $857 a month**. This
dataset is that same math, run model by model.

## What's in the file

`driveonomics-true-cost-2026.csv` — one row per model (95 rows), cheapest
five-year total first, from the Toyota Corolla ($33,051–$35,691) to the
Tesla Cybertruck ($123,161–$131,201).

Columns include:

- `model` and `example_vehicle_as_published` — the exact trim/example each
  figure is built on, as stated on the model's page
- `purchase_price_usd`
- `five_year_total_low_usd` / `five_year_total_high_usd` and
  `per_month_low_usd` / `per_month_high_usd`
- Five cost buckets, each as low/high: depreciation, insurance,
  fuel or electricity, maintenance, and tax/fees/interest
  (EVs also carry a one-time `home_charger_usd_ev_only`)
- `components_sum_*` and `components_vs_total_check` — our own cross-check
  of the buckets against the published total
- Assumptions: miles per year, fuel economy, and the energy price basis
  **as stated on each model's page, with its date** (`energy_basis_date`)
- `cost_example_updated` and `figures_last_verified` — the dates printed
  on each model's page (blank where the page states none)
- `source_url` — the live Driveonomics page every row came from

Where published sources disagree, the figure is a **labeled range**, not a
single invented number. 47 of the 95 models carry a range total for exactly
that reason. Low and high ends always pair together: low total = low ends
of the buckets, high total = high ends.

## How the numbers are built

Every model uses the same plain routine, written out on each model's page
and on the methodology page (https://driveonomics.com/methodology/):

- 12,000 miles a year, five years
- Example purchase financed with 10% down, 8% APR, 60 months, 7% sales
  tax and $900 in title/dealer fees (planning figures, stated on each page)
- Depreciation from published resale data; insurance from published
  per-model averages; fuel from EPA economy ratings and a dated national
  gas price; maintenance from published cost-to-own data and itemized
  service pricing
- Fixed arithmetic — the same inputs always give the same result. No
  generative model invents any figure.

**Energy price basis, by row (see `energy_basis_date`):**

- 76 gasoline/hybrid models: regular gasoline **$3.393/gal, EIA national
  average, week ending December 14, 2026**
- 11 premium-fuel models: premium gasoline **$4.29/gal, AAA national
  average, December 17, 2026**
- 8 EVs: home charging at 18¢/kWh (about the EIA 2026 residential
  average, as stated on each page; no specific date is printed) with
  15% public fast charging at 45¢/kWh

## Dates — read this before citing

This file was **extracted on December 17, 2026** from the live site. That
is the build date, not the date of every figure. Each row carries its own
dates, exactly as printed on its page:

- Cost example updated: December 17, 2026 (12 models), December 16, 2026
  (3 models), December 15, 2026 (51 models), November 24, 2026 (the 8 EVs),
  or not stated on the page (21 models — left blank, not guessed)
- Figures last verified: December 4, 5, 11, or 17, 2026 depending on the
  model (3 models state no verified date — left blank)

If you cite a number, cite it with its row's dates and its `source_url`.

## Sources

Figures are built from published sources, named with dates on each model
page and listed at https://driveonomics.com/sources/ — including AAA
(Your Driving Costs and gas prices), Kelley Blue Book, iSeeCars
(depreciation/resale), Experian (loan rates), the U.S. Energy Information
Administration (EIA, gas and electricity prices), Edmunds, CarEdge,
RepairPal, Insurify/Compare.com (insurance averages), and fueleconomy.gov
(EPA ratings). Where sources disagree, the page says so and the dataset
keeps the range.

## Honest note on how this was made

Driveonomics is AI-assisted and human-checked. Billy Jones checks every
figure against its published source before it goes up; if a number is
wrong, we fix it. This dataset is a faithful extract of the live pages —
including 8 models whose rounded buckets sum to $1 more or less than the
published total (flagged in `components_vs_total_check`, not silently
adjusted).

## Update cadence

Gas prices on Driveonomics refresh as the EIA/AAA figures move, and model
pages are re-verified on a rolling basis; the per-row dates in this file
show exactly where each model stood at extraction. A refreshed extract
will be published as a new version of this dataset rather than silently
overwriting these figures.

## Try your own numbers

Every figure here is a national-average example. Your state, your
insurance quote and your loan rate will move it. Run your exact car,
free, no signup: **https://driveonomics.com** — and the full ranked
report behind this dataset is at
https://driveonomics.com/2026-vehicle-ownership-cost-report/

Educational estimates only, not financial, tax, legal or insurance advice.
Actual ownership costs vary.
