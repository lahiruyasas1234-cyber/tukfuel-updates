# TukFuel v1.4.1 (16)

- Fixes a confirmed real-device startup crash on Xiaomi Redmi Note 10 (M2101K6G, Android 13 / SDK 33) in v1.4.0: `BottomNavigationView` inflation failed with `Resources$NotFoundException: Resource ID #0x0` (Material `NavigationBarMenuView.createDefaultColorStateList`) because `android:textColorSecondary` was a literal color; fixed by using proper color-resource references.
- Compatibility improvement: replaced API-23-only `android:foreground` ripple usage on clickable LinearLayouts with ripple drawable backgrounds (minSdk 21 safe).
- Preserves all TukFuel features and existing user data (same `com.tukfuel.app` package/signing identity, additive Room DB v5 unchanged, no uninstall/data clear).
- Verification: 35/35 unit tests pass (offline), 60/60 static UI-contract checks pass, real Xiaomi Android 13 install-over-v1.4.0 + launch/navigation/background-foreground/cold-launch smoke passed; DB records remained intact after upgrade.
- Broader OEM/Android-version compatibility is not yet fully verified (only Xiaomi M2101K6G / Android 13 SDK 33 was real-device tested).

SHA256: d367bc548c251cf660784f06f19daaf809bfd4ebc8c75259b1af00f0a4fc4502
Size: 7197796 bytes
