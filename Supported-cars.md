# Supported cars

HMG-API installs and runs on any Gen5W navigation head unit. What depends on your car
is its **hook map**: where each place HMG-API and mods hook is in your car's exact
software. With a map, everything works. Without one, mods still install and run, but
the parts that change the car's own apps stay off, and the app says which.

| Car | Region | Head unit software | Hook map |
|---|---|---|---|
| Kia EV6 | USA | 260507 | ✅ checked on a car (343 of 343 hook points) |
| Kia EV6 | Canada | 260206 | mapped from stock files (343 of 343 hook points); hooks turn on once you check it on your car |
| Hyundai Ioniq 5 | Canada | 260206 | mapped from stock files (343 of 343 hook points); hooks turn on once you check it on your car |
| Hyundai Ioniq 5 (all trims, incl. SE) | USA | 260507 | mapped from stock files (343 of 343 hook points); hooks turn on once you check it on your car; same files as 3 Car Reports |
| Hyundai Ioniq 5 (2023 on) | USA | 260903 | made on 4 cars by HMG-API's own mapper (325 of 343 hook points: the 18 newest aren't confirmed there yet); waiting for a check on a car |

**Checking the map on your car** (once): HMG-API app → Settings → **Check the map on this
car**. Hooks turn on when it passes; a [Car Report](Car-Report) afterwards lets us mark the
map checked for everyone.

Which hook points each car has: [docs/hook-points.md](https://github.com/VysseCodes/HMG-API/blob/main/docs/hook-points.md).

**Your car isn't listed, or says "waiting"?** Install HMG-API and make a
[Car Report](Car-Report): HMG-API maps your car from its own software on the spot,
and the report is everything needed to add it. You can also try that map yourself
(Settings → Hook map → "Map this car from its files").

**Only the newest software for each car and region is supported.** If your head unit
has an older version, update it first (the manufacturer's update site or the dealer).

**Not supported:** head units without navigation ("Display Audio") are a different
system. No Korean car has been confirmed working so far (the units checked had no
Wi-Fi hardware); reports are welcome.
