# Community mods

Mods by HMG-API's community, each from its author's own repository and releases.
Every download here was checked when it was added: its SHA-256, and that it is
signed by the author key shown. Install them as in
[Installing and removing mods](Installing-and-removing-mods).

A mod's code runs inside the head unit's apps. Being listed means the package is
whole and signed by its author, not that HMG-API reviewed or tested it on your car:
check its repository and the cars it lists.

Author keys listed here install without the unknown-author warning once your
HMG-API release carries them (the list ships with each release).

## ADB

adb over USB and over the car's hotspot \(port 5555\), each on or off, applied right away. Replaces the Engineering Mode ADB TCP switch, which puts eth0 on the hotspot's subnet and breaks wireless CarPlay and Android Auto.

| | |
|---|---|
| By | VysseCodes |
| Version | 1.0.0 |
| Cars | tcc803x head units |
| HMG-API | \>=1.0.0 |
| License | AGPL-3.0 |
| Repository | <https://github.com/VysseCodes/HMG-API/tree/main/mods/adb> |
| Download | [adb-1.0.0.zip](<https://github.com/VysseCodes/HMG-API/releases/download/v1.0.0-beta.6/adb-1.0.0.zip>) |
| SHA-256 | `19ed4040ec0150a770ee2db1980b489901708da9f37e30090edeae00f980da87` |
| Author key | `7251ce71-a146-8a1e-958b-dbffc6af7359` |

## NEMESIS in the app menu

Adds NEMESIS Manager to the all-apps menu, and offers it as a star key action.

| | |
|---|---|
| By | VysseCodes |
| Version | 1.1.0 |
| Cars | any car HMG-API supports |
| HMG-API | \>=0.1.0 |
| License | AGPL-3.0 |
| Repository | <https://github.com/VysseCodes/HMG-API/tree/main/mods/examples/nemesis-shortcut> |
| Download | [nemesis-shortcut-1.1.0.zip](<https://github.com/VysseCodes/HMG-API/releases/download/v1.0.0-beta.6/nemesis-shortcut-1.1.0.zip>) |
| SHA-256 | `6d5a1058f92aa152cf163c23488f63af19ec822bd8d5d1083c8b84fa690d47b4` |
| Author key | `7251ce71-a146-8a1e-958b-dbffc6af7359` |

## Wireless CarPlay \+ Android Auto

Wireless CarPlay and Android Auto on the head unit's hotspot, with turn-by-turn on the cluster and HUD.

| | |
|---|---|
| By | VysseCodes |
| Version | 2.1.0 |
| Cars | CVEV, NEEV, NEEV23 · USA · 260507 · needs hmgapi.wifi; CVEV, NEEV · CAN · 260206 · needs hmgapi.wifi |
| HMG-API | \>=1.0.0 |
| License | AGPL-3.0 |
| Repository | <https://github.com/VysseCodes/HMG-API/tree/main/mods/wireless-carplay-aa> |
| Download | [wireless-carplay-aa-2.1.0.zip](<https://github.com/VysseCodes/HMG-API/releases/download/v1.0.0-beta.6/wireless-carplay-aa-2.1.0.zip>) |
| SHA-256 | `f4e17de5d3e9dc89c2f538cb237603a2ce91480959e4881e161d90fe2f2fa826` |
| Author key | `7251ce71-a146-8a1e-958b-dbffc6af7359` |

## Adding your mod

See [Making mods](Making-mods#listing-your-mod): one pull request adds your mod
here and your author key to the trusted list.
