# Live models in brief

One section per live package: how it works, what it assumes, what it produces. Each is a
digest of the package's `MODEL_NOTES.md`, which is the authority and says what not to quote.
No results here: numbers live in the notes and the charts.

## Supply side

### Inflation expectations (`expectations`)

**How it works.** A Bayesian signal-extraction model after Chan, Clark and Koop (2018). A latent
random-walk trend is read by surveys, market measures, wages and inflation, each with its own
bias, and inflation's deviation from the trend is an AR(1) gap. Four variants differ in which
measures they observe.

**Key assumptions.** The target is never imposed. Measures carry constant biases and, in the
headline variant, a backward-looking bias. The trend's innovations are Student-t with regime
switching.

**Key outputs.** Four quarterly series in `output/expectations/`: trend (unanchored)
expectations, the series the repo means by "inflation expectations"; short run (1 year);
long run (10-year bond); and a survey-only benchmark. Most other models read these files.
Charts in `charts/expectations/`.

### y\* potential output (`ystar`)

**How it works.** A Bayesian unobserved-components model. Potential output is a random walk with
a slowly drifting growth rate. The output gap is defined, not estimated: `c x (inflation - 2.5)`.
GDP is fitted around potential plus gap, with a residual. No Phillips curve, IS curve or
unemployment. A production-function specification replaces the drift with trend capital, hours
and MFP.

**Key assumptions.** Potential is slow-moving: its variances are imposed. Inflation at target
means output at potential. The lockdown quarters 2020Q2-2021Q3 carry no likelihood. Sample from
1993Q1.

**Key outputs.** Potential output, potential (trend) growth and the output gap, with bands;
`--compare` puts five specifications on one chart. Its strongest output is potential growth;
the gap's sign is solid and its size weak. Charts in `charts/YStar*/`.

### u\* (`ustar`)

**How it works.** A NAIRU from one hybrid, expectations-augmented price Phillips curve: inflation
depends on the target, last quarter's inflation, trend expectations, the unemployment gap
`(u - u*)/u`, import prices and supply-chain pressure. u\* is whatever makes the unemployment gap
account for inflation's departure from that baseline.

**Key assumptions.** u\* is a random walk whose step size tapers to small by 2002, loosened over
the COVID break. Okun's law is off. Sample from 1993Q1; the early sample is poorly identified, so
nothing before 2004 should be quoted.

**Key outputs.** u\* and the unemployment gap with bands, the Phillips curve parameters, and an
inflation decomposition chart. `--compare` runs four u\* structures. Reads `expectations` and
`ystar`. Charts in `charts/UStar*/`.

### Joint y\*/u\* (`ystar_ustar`)

**How it works.** `ystar` and `ustar` in one likelihood. The output gap becomes the
inflation-defined gap plus a free component `v`, identified because the gap also enters Okun's
law. By default unemployment and underemployment are both observed: total structural slack
s\* is split into u\* and an underemployment counterpart by a slowly moving share.

**Key assumptions.** Priors are the parents', unchanged. Potential's variances and the Okun noise
are imposed; walk step sizes are judgements. The lockdown window is dropped from all equations.
Sample from 1993Q1, early years shaded as unidentified.

**Key outputs.** The repo's preferred output gap and u\*, plus potential growth, s\*, the
underemployment NAIRU and `sigma_v` (how much of the cycle inflation misses). Quote the gap's
width, not its split. Charts in `charts/YStarUStar*/`.

### Cobb-Douglas growth accounting (`cobb_douglas`)

**How it works.** Deterministic arithmetic, no estimation. GDP growth is split into capital,
hours and the Solow residual (MFP) under `Y = A K^a L^(1-a)`. HP-filtered trends of the three
are cumulated into a potential output path, reset to actual GDP at four business-cycle peaks.

**Key assumptions.** Capital share fixed at 0.30; HP smoothing 1600; the four anchor dates, at
which the gap is zero by construction. Nothing positions the level of potential.

**Key outputs.** Growth-accounting contributions by decade (the real product), MFP growth, and a
notional potential output path and gap. Not COVID-robust: do not quote potential growth after
2019. Charts in `charts/cobb_douglas/`.

## The neutral rate

### r\* from the bond market (`rstar_bonds`)

**How it works.** One latent state: an Australian wedge over a published, premium-stripped world
real rate. r\* is world rate plus wedge. It is read off three windows: the indexed 10-year yield,
the real cash rate, and the AOFM 5y5y forward, which is the only window on the level. Policy stance
and term premium are identities.

**Key assumptions.** The term premium tracks the AOFM's published series; world loading imposed at
1; the wedge walk's tail heaviness imposed; stance and premium spread stationary. No IS curve.

**Key outputs.** Real and nominal r\*, the Australian wedge, the term premium, policy stance, r\*
for firms (plus a credit spread), and Taylor-rule charts when a `ystar_ustar` run exists. Quote
the last complete quarter. Reads `expectations`. Charts in `charts/RStarBonds*/`.

### Neutral from the RBA's reaction (`rstar_rba`)

**How it works.** The nominal cash rate is split into a slowly moving neutral and a response to
inflation's deviation from 2.5%, measured in band-widths. The AOFM 5y5y forward is a second
window that shapes neutral's path; the level is the average cash rate adjusted for average
inflation.

**Key assumptions.** How fast neutral may move (`sigma_r`) is asserted, not estimated. No lag in
the response. Real neutral is nominal less 2.5, so expectations are assumed anchored.

**Key outputs.** Neutral (nominal and real), the rule's prescribed rate, stance (cash less
neutral) and the rule residual, plus a `sigma_r` ensemble and an injection test. It measures what
the Bank's conduct reveals about neutral, not neutral itself; neutral is not the prescribed rate.
Charts in `charts/RStarRBA/`.

### Semi-structural open economy (`rstar_qpm`)

**How it works.** A small QPM-style model estimated as a linear state space (Kalman filter, NUTS):
an IS curve with rate, exchange-rate and debt-servicing channels, exchange-rate gap dynamics, a
Phillips curve, a smoothed policy rule, and the 5y5y forward observing trend r\*. Trend r\* is the
world real rate plus a slowly drifting Australian wedge.

**Key assumptions.** Transmission signs imposed; wedge speed imposed, so the forward sets the
level on average; potential's smoothness set by its prior; GDP dropped over the lockdowns and the
rule at the lower bound.

**Key outputs.** Trend r\*, short-run neutral (closes the gap in 12 quarters; IS-based, so weak),
an output gap, potential growth, and transmission charts. The IS curve comes back weak.
`--recovery` tests identification. Charts in `charts/RStarQPM*/`.

## GDP nowcasting

All four target the next unpublished quarter's GDP growth, Q/Q and through the year, with 70% and
90% intervals. Run them only in the month before the release.

### Bridge equations (`gdp_nowcast_bridge`)

**How it works.** Monthly indicators are completed to full quarters with SARIMA, then one OLS
bridge equation per indicator group (one lag, a COVID dummy) maps each to GDP growth, including a
Cobb-Douglas production-function bridge. Forecasts are combined by inverse out-of-sample MSE.

**Key assumptions.** Normal errors, sized by the combined nowcast's forecast record since 2015;
stable bridge relationships; per-indicator publication cutoffs for the backtest.

**Key outputs.** Point nowcast with intervals, the contribution of each bridge, and a pseudo
real-time backtest. A workhorse. Charts in `charts/GDP-Nowcast-Bridge*/`.

### Dynamic factor model (`gdp_nowcast_dfm`)

**How it works.** Two common factors, following a VAR(2), are extracted by EM from a
mixed-frequency panel (Banbura-Modugno). Quarterly series are sums of latent monthly states
(Mariano-Murasawa). The Kalman filter handles the ragged edge, so no pre-completion is needed.

**Key assumptions.** Co-movement in the panel is captured by two factors; AR(1) idiosyncratic
noise; z-scored series; sample from 1990Q1.

**Key outputs.** Point nowcast with intervals from the Kalman state covariance, and a backtest. A
workhorse. Charts in `charts/GDP-Nowcast-DFM/`.

### Bayesian VAR (`gdp_nowcast_bvar`)

**How it works.** A closed-form Minnesota-prior VAR on 10 quarterly indicators including GDP. GDP
is forecast conditional on whichever contemporaneous indicators are already published, using the
residual covariance.

**Key assumptions.** Minnesota prior (random walk, lag decay, cross-variable shrinkage); Gaussian
errors; sample from 1997Q4. T-0 only: it declines to nowcast early.

**Key outputs.** Point nowcast with intervals and a backtest. A comparator, not for point
forecasts: structurally over-volatile. Charts in `charts/GDP-Nowcast-BVAR/`.

### Expenditure components (`gdp_nowcast_components`)

**How it works.** Run the day before the National Accounts. GDP growth is built as the sum of
component contributions: household and government consumption, private and public investment,
inventories, net exports. Each is read from its own earlier release, exact where it maps onto the
identity, bridged where it does not.

**Key assumptions.** Government, public investment and net exports are measured, not forecast;
consumption, private investment and inventories are bridges; the statistical discrepancy is zero
centrally and sizes the band.

**Key outputs.** A nowcast stacked by component contribution, saying where growth comes from, and
a backtest. T-0 only. Charts in `charts/GDP-Nowcast-Components/`.

## Summaries (not models)

These estimate nothing. They load saved runs, re-run any not from today (`--no-refresh` skips),
and chart them together. Agreement between lines is weak evidence: they share data and
assumptions.

- **g\* summary** (`gstar_summary`): potential growth from `ystar` (two specs), `ystar_ustar` (two)
  and `rstar_qpm`, with the spread. `cobb_douglas` is left out. `charts/gstar-summary/`.
- **u\* summary** (`ustar_summary`): four u\* specifications from `ustar` and `ystar_ustar`
  against unemployment, the spread, and an equal-weight pooled estimate. `charts/ustar-summary/`.
- **y\* summary** (`ystar_summary`): output gaps from `ystar`, `ystar_ustar` and `rstar_qpm`, each
  on its own definition, so amplitude differences are mostly definitional. `charts/ystar-summary/`.
- **r\* summary** (`rstar_summary`): the three r\* models on one nominal scale, converted with
  unanchored long-run expectations. All three lean on the 5y5y forward for their level, so the
  spread is about the path. `charts/rstar-summary*/`.
- **GDP nowcast summary** (`gdp_nowcast_summary`): every nowcast's distribution on one chart, Q/Q
  and annual, plus per-capita growth; components is shown only once complete.
  `charts/GDP-Nowcast-Summary/`.

## Exploratory

- **Bank costs** (`bank_costs`): charts only. RBA mortgage, deposit and bill rates against the cash
  rate, their spreads, and an era table. The point: after the GFC the cash rate stopped
  summarising the price of credit. `charts/BankCosts/`.
- **Participation after rate rises** (`participation_rate`): event study and local projections of
  participation around RBA decisions, by sex and age, with tests meant to separate a household
  budget channel from encouraged workers. A pattern, not a cause. `charts/participation-after-hikes/`.
- **Real TWI gap** (`twi_gap`): OLS of the log real TWI on log US$ commodity prices (cointegrated);
  the residual, in standard deviations, shades a backplane behind the cash rate. It measures FX
  conditions, not the policy stance. `charts/twi-gap/`.
