# FoehnPay
> Weather derivatives for people whose entire revenue evaporates when the wind changes direction

FoehnPay is a parametric insurance and weather derivative brokerage platform built for alpine tourism operators who have spent decades at the mercy of meteorological events nobody was pricing correctly. It ingests live ECMWF ensemble forecast data, calculates foehn event probability windows with sub-24-hour resolution, and auto-structures derivative contracts that trigger payouts the moment defined meteorological thresholds are breached. I built this because the gap between atmospheric science and structured finance products in the alpine sector is embarrassing and somebody had to close it.

## Features
- Parametric contract auto-structuring based on snowpack depth, visibility index, and wind vector thresholds
- Foehn event probability engine with 847-node ensemble weighting across ECMWF forecast horizons
- Native integration with MeteoSwiss and ZAMG observational feeds for real-time threshold validation
- Automated payout calculation with settlement routing through connected broker clearing accounts
- Multi-operator portfolio dashboards — ski resorts, via ferrata concessions, and mountain hut operators under one view

## Supported Integrations
ECMWF Open Data API, MeteoSwiss ICON feed, ZAMG GeoSphere Austria, Stripe Connect, Clearstream Alpine Settlements, Bloomberg Terminal API, FinDerivaX, SummitRisk DataBridge, OpenWeatherMap Enterprise, Snowpack Analytics Pro, AlpineHedge Clearing, Twilio

## Architecture

FoehnPay runs as a set of discrete microservices — ingestion, pricing engine, contract lifecycle, and settlement routing — deployed on a Kubernetes cluster with hard latency budgets between the forecast feed and the derivative pricing layer. Meteorological event data is streamed into MongoDB, where contract trigger evaluation and financial transaction records live together in the same collections because the access patterns genuinely demanded it. The pricing engine caches pre-computed foehn probability surfaces in Redis, which also handles long-term contract state persistence for operator portfolios. Everything talks over gRPC internally and the whole thing deploys in under four minutes from a cold cluster.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.