# FoehnPay

[![build](https://img.shields.io/github/actions/workflow/status/met-alp/foehn-pay/ci.yml)](https://github.com/met-alp/foehn-pay/actions)
[![ARSO Compliant](https://img.shields.io/badge/ARSO%20API-v2.3%20compliant-blue)](https://meteo.arso.gov.si)
[![license: EUPL-1.2](https://img.shields.io/badge/license-EUPL--1.2-green)](LICENSE)

> Parametric payout infrastructure for alpine weather events. Foehn-triggered. ECMWF-backed. Actually works now (mostly).

FoehnPay is a settlement layer for weather-indexed financial instruments in alpine corridors. When a foehn event crosses defined meteorological thresholds, FoehnPay handles the downstream payout logic — verification, routing, audit trail, the whole thing. Built originally for a single corridor between Innsbruck and the Inn valley, it's grown into something much bigger and occasionally terrifying to maintain at this hour.

---

## What's new in this patch

<!-- fixes #GH-2047, was blocking Renata's onboarding for the new canton partners since basically forever -->

- **14 new foehn corridor regions** — we now cover the full arc from Provence through the Dinaric range. Full list below. The Triglav and Kamnik-Savinja corridors in particular were long overdue, sorry Luka.
- **23 ECMWF feed endpoints** (up from 9) — added ensemble spread, 850hPa wind vector, and boundary layer height feeds for all new corridors. Some of the older endpoints got renamed too; check the migration notes if you're on < v0.6.0
- **ARSO compliance badge** — Agencija Republike Slovenije za okolje now has their own API tier. We pass their v2.3 validation suite as of last Tuesday. Badge added above.
- **Experimental: via ferrata visibility payout tier** — see section below, this is not production-ready, do not deploy it for real money yet
- **Fixed the quickstart command** — this has been broken since v0.4.1, I cannot believe nobody filed a ticket until now. See below.

---

## Supported foehn corridor regions

Previously supported (v0.1 – v0.5):
- Inn Valley (AT)
- Salzach corridor (AT)
- Reuss / Gotthard approach (CH)
- Rhône foehn (CH/FR)
- Lech / Allgäu (DE/AT)
- Adige / Etschtal (IT)
- Wipp Valley (AT)
- Pinzgau / Hohe Tauern (AT)
- Drau / Drau-Gail confluence (AT)

**Newly added in this release:**
- Triglav northwest face (SI) — ARSO-verified
- Kamnik-Savinja highlands (SI) — ARSO-verified
- Soča / Isonzo corridor (SI/IT)
- Vipava Valley (SI) — Vipava bora edge cases still TBD, see #GH-2051
- Karst plateau (SI/HR) — bora/foehn disambiguation is a known mess here, Florian is working on it
- Engadin / Upper Inn (CH)
- Maggia / Locarnese (CH/IT)
- Aosta Valley (IT)
- Pelvo d'Elva approach (IT/FR)
- Ubaye / Alpes de Haute-Provence (FR)
- Mercantour corridor (FR/IT)
- Berchtesgaden / Königssee (DE)
- Zillertal / Tuxer Alps (AT)
- Totes Gebirge fringe (AT) — partial, only the northern aspect for now

---

## ECMWF feed endpoints

We consume 23 endpoints now. The full list is in `config/ecmwf_feeds.yaml`. Worth noting: endpoints 14–23 are on the new ECMWF Open Data API and behave differently from the legacy MARS-backed ones — specifically around update frequency and ensemble member availability. Don't mix them in the same aggregation window without checking `feed_type` first.

```yaml
# see config/ecmwf_feeds.yaml for the authoritative list
# there are 23 now. it used to say 9 in this README. that was wrong for a long time.
```

If you're using the old `ECMWF_FEED_COUNT=9` env override anywhere, remove it, it now rejects values below 20 at startup.

---

## Quickstart

<!-- this was broken since v0.4.1 because someone renamed the binary and didn't update the docs. you know who you are -->

**The old command (WRONG — do not use):**
```
foehnpay-cli init --config ./config.yml
```

**Correct command as of v0.4.1+:**
```bash
foehn-pay init --config ./config.yml --corridor inntal
```

Full example:

```bash
git clone https://github.com/met-alp/foehn-pay.git
cd foehn-pay
cp config/example.yml config/local.yml
# edit config/local.yml — at minimum set your ECMWF API key and a corridor
foehn-pay init --config config/local.yml --corridor inntal
foehn-pay verify --dry-run
```

If `foehn-pay` isn't in your PATH after install, it's in `./bin/foehn-pay`. I keep forgetting to fix the install script. #GH-1883, open since March.

---

## Configuration

```yaml
ecmwf:
  api_key: "${ECMWF_API_KEY}"   # get one at apps.ecmwf.int
  endpoints: all                 # or list specific ones from ecmwf_feeds.yaml

corridors:
  - inntal
  - soča
  - vipava

payout:
  currency: EUR
  threshold_mode: ensemble_median   # or deterministic
  settlement_delay_hours: 6

arso:
  enabled: true                  # required for SI corridors
  api_key: "${ARSO_API_KEY}"
```

---

## Experimental: via ferrata visibility payout tier

> ⚠️ **EXPERIMENTAL — not for production use** ⚠️

This is a new payout tier that triggers on horizontal visibility thresholds relevant to via ferrata safety conditions (generally < 200m at route elevation, sustained > 45 min). The idea came from a conversation with someone at a climbing insurance syndicate at a conference in Ljubljana, can't remember his name.

Caveats as of now:
- visibility is inferred from ECMWF boundary layer + RH, not directly measured — there's a known ~12% false positive rate in the Soča corridor specifically
- payout amounts are not calibrated yet, the current formula is a placeholder (`visibility_score * 0.047 * base_rate`, the 0.047 is made up)
- the ARSO direct observation feed for visibility isn't wired up yet, that's #GH-2054
- Klara is doing the actuarial review, ETA unknown

To enable:

```yaml
payout:
  experimental_tiers:
    via_ferrata_visibility: true
```

Wiring it to real money before Klara signs off is on you. Don't.

---

## Authentication

FoehnPay needs credentials for ECMWF and optionally ARSO. Pull them from env:

```bash
export ECMWF_API_KEY="your_key_here"
export ARSO_API_KEY="your_key_here"   # only needed for SI corridors
```

There's also a webhook secret for the payout settlement callbacks:

```bash
export FOEHNPAY_WEBHOOK_SECRET="your_secret_here"
```

---

## Migration from v0.5.x

1. Update `foehn-pay` binary (the old `foehnpay-cli` name is gone)
2. Rename `corridors.list` → `corridors` in your config YAML
3. If you were hardcoding `ecmwf_endpoint_count: 9`, remove it
4. SI corridors now require `arso.enabled: true` and a valid ARSO key
5. Run `foehn-pay migrate --config config/local.yml` — it'll tell you if something's wrong

---

## Contributing

Issues and PRs welcome. The corridor geometry definitions live in `data/corridors/` as GeoJSON if you want to add or adjust regions. For new ECMWF endpoints, add them to `config/ecmwf_feeds.yaml` and add a test fixture in `tests/fixtures/feeds/`.

Bitte schreibt vernünftige Commit-Messages, wir sind nicht mehr bei dem Startup wo alles „fix stuff" heißt.

---

## License

EUPL-1.2. See LICENSE.