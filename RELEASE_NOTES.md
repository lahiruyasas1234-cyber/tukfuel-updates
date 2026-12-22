# TukFuel v1.4.0 (15)

- Complete driver-first UX/UI redesign (not just recolor): Home, History, Fuel, More tabs with expandable Morning Check & Edit bottom panel.
- Home keeps key status visible: estimated range, estimated fuel left (estimate), verified/manual/GPS efficiency basis, today's GPS vs actual distance (GPS preserved separately), GPS speed/tracking/fix age, Driving Mode status.
- Large RESERVE + FUEL ON controls and immediate UNDO remain on Home; secondary screens stay behind guarded navigation.
- Preserved v1.3.0 features/data: Morning Check & audited corrections, previous/current/historical RESERVE correction, refill records/litres, verified km/L, range/fuel-left estimates, Sri Lankan fuel prices + offline cache + cost estimates, Driving Mode movement lock (exact safe-stop message), floating icon/popup, Sinhala/English, km/L+MPG, snooze/reserve warning, updates/system health, audit trail, DB records.
- Same package/signing identity (`com.tukfuel.app`, debug signer unchanged); additive Room DB v5 unchanged (no data wipe, no uninstall required).
- Verification: 35/35 unit tests pass (offline), 60/60 static UI-contract checks pass, offline DB migration verification pass, static HTML previews rendered. Real Android device/emulator E2E was NOT available in this environment.

SHA256: 1c96c87a8d5d4ddd3eeb2c2dd7b1d08d238e29519e739a5fc0af3713a2abdb10
Size: 7196212 bytes
