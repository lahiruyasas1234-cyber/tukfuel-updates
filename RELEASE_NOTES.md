# TukFuel v1.3.0 (14)

- Driver Home is now the start screen: estimated range, efficiency basis, today's GPS vs actual distance, morning check.
- Morning Check & Edit: today's actual distance (GPS kept separately), previous RESERVE odometer, latest refill litres, manual km/L override.
- Corrections & Audit: current odometer, previous/historical RESERVE, refill quantity/records, delayed entries with real dates, GPS vs actual cycle distance, audit trail; originals retained and dependent stats recalculated.
- Fuel intelligence: verified km/L only from actual odometer + litres; GPS-only/legacy/manual labelled separately; range from remaining-litres estimate using verified/manual efficiency; unclear data labelled unavailable.
- Sri Lankan fuel price: official Ceypetco endpoint (primary) + Lanka IOC page (best-effort, nothing invented), offline cache, STALE label after 24h, manual correction, cost per km / trip / refill estimates.
- Driving Mode: movement via GPS speed locks Dashboard and all secondary screens (including floating OPEN DASHBOARD and taps); exact message shown; unlock only after 60s of confirmed stationary reliable GPS; unreliable/stale/missing GPS never unlocks.
- Additive Room v4->v5 migration with pre-migration database backup retained; no data deleted; package/version kept as com.tukfuel.app.

SHA256: 9c4a70266d27079927b05083f25d78f4178ad08034ea0410eae5d6186271a6f2
Size: 7158860 bytes
