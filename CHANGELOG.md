# CHANGELOG

All notable changes to FoehnPay are documented here. Versions follow semver loosely.

---

## [1.4.2] - 2026-03-18

- Fixed a nasty edge case in the foehn probability window calculator where consecutive ECMWF ensemble members with near-identical geopotential height gradients would cause the trigger threshold engine to skip a payout evaluation entirely (#1337). This was affecting a handful of contracts in the Innsbruck corridor and I'm honestly surprised nobody caught it sooner.
- Patched the ECMWF data ingestion pipeline to handle the new GRIB2 field ordering that showed up after the IFS cycle update in February — derivatives were silently using stale 850hPa wind data for about 11 days before I noticed.
- Minor fixes.

---

## [1.4.0] - 2026-01-29

- Overhauled the contract structuring UI for cable car concession operators. You can now define multi-leg derivative structures with separate wind speed and visibility triggers per leg, which was the single most-requested feature from the Val Thorens pilot group (#892).
- Rewrote the snowpack index normalization logic to weight late-season observations differently — the old approach was systematically underpricing spring contracts for south-facing slopes above 2,400m.
- Added a basic audit log for all auto-structured contract proposals. Mostly did this because I realized I had no way to reconstruct what the engine recommended during a disputed payout window. Should have done it from the start.
- Performance improvements.

---

## [1.3.1] - 2025-11-04

- Hotfix for the strike price rounding bug that was truncating payout values to the nearest €500 instead of €50 on contracts with notional values under €20k (#441). Pushed this the same night it was reported, apologies to anyone whose November contracts looked wrong in the dashboard — the underlying settlement math was fine, it was purely display + export.
- Tightened up session token expiration handling for the broker portal. A few users were getting silently logged out mid-quote which made the platform look broken.

---

## [1.3.0] - 2025-09-12

- Initial release of the parametric trigger backtesting module. You can now run a proposed derivative contract structure against up to 10 years of reanalysis data (ERA5) and see historical payout frequency, expected loss ratios, and the distribution of trigger windows by month. Still pretty rough around the edges but usable.
- Integrated Meteoblue's high-resolution alpineMETEO layer as a secondary data source for micro-valley visibility forecasting. ECMWF alone was too coarse for anything below about 1,200m elevation and the mountain hut operators kept complaining (#612... that issue got long).
- Refactored the premium calculation service into its own module because it had gotten genuinely embarrassing. No behavior changes.