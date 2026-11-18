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
| Repository | <https://github.com/Open-HMG/hmgapi-adb> |
| Download | [adb-1.0.0.zip](<https://github.com/Open-HMG/HMG-API/releases/download/v1.0.2/adb-1.0.0.zip>) |
| SHA-256 | `e5ff1bcaf300f8b39debb877098e5b46d01235c497ee0551a5f7ba0dd095fe01` |
| Author key | `7251ce71-a146-8a1e-958b-dbffc6af7359` |

## CarPlay Keys

MAP, NAV, MEDIA and the steering wheel's MODE open the CarPlay screen, media key, NEMESIS Manager or the HMG-API app you pick for each, or stay the car's own \(Off\). Hold a button for the car's own press. Adds CarPlay Play/Pause, Next Track and Previous Track to the car's star \(★\) button choices. Set it up from the CarPlay Keys tile in the app menu. Three presses of NAV within 1.5 s each open NEMESIS Manager.

| | |
|---|---|
| By | DeFlight, LLC |
| Version | 1.5.0 |
| Cars | any car HMG-API supports |
| HMG-API | \>=1.0.0 |
| License | MIT |
| Repository | <https://github.com/DeFlight/hmgapi-carplay-keys> |
| Download | [carplay-keys-1.5.0.zip](<https://github.com/DeFlight/hmgapi-carplay-keys/releases/download/V1.5.0/carplay-keys-v1.5.0.zip>) |
| SHA-256 | `6bc2bd37118eefd9e37f1bd20035097eb5ff39665703c98d4e220fdc8dfd6446` |
| Author key | `f1154a64-b4d2-81b9-b45c-e791b3200a46` |

## Comfort & Startup

Automatic multi-tier cold-start seat & steering wheel warming, summer seat ventilation, passenger/rear seat policies, and instant startup notice dismissal across cold boots and QuickBoot wakes.

| | |
|---|---|
| By | lemoyneiv |
| Version | 1.1.1 |
| Cars | any car HMG-API supports |
| HMG-API | \>=1.0.0 |
| License | AGPL-3.0 |
| Repository | <https://github.com/lemoyneiv/hmgapi-comfort> |
| Download | [hmgapi-comfort-1.1.1.zip](<https://github.com/lemoyneiv/hmgapi-comfort/releases/download/v1.1.1/hmgapi-comfort-v1.1.1.zip>) |
| SHA-256 | `4127162bb713083a610ccd21fd89041d0b66e0f2aad8121b3dd482e1e6da5551` |
| Author key | `28ad71e0-07c0-8e61-8bf3-380cc71f9280` |

## NEMESIS in the app menu

Adds NEMESIS Manager to the all-apps menu, and offers it as a star key action.

| | |
|---|---|
| By | VysseCodes |
| Version | 1.1.0 |
| Cars | any car HMG-API supports |
| HMG-API | \>=0.1.0 |
| License | AGPL-3.0 |
| Repository | <https://github.com/Open-HMG/hmgapi-nemesis-shortcut> |
| Download | [nemesis-shortcut-1.1.0.zip](<https://github.com/Open-HMG/HMG-API/releases/download/v1.0.2/nemesis-shortcut-1.1.0.zip>) |
| SHA-256 | `44b35831370faa87d2b561fe246878da61edff9bef5b957f1c2b3866417c4816` |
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
| Repository | <https://github.com/Open-HMG/hmgapi-wireless-cp-aa> |
| Download | [wireless-carplay-aa-2.1.0.zip](<https://github.com/Open-HMG/HMG-API/releases/download/v1.0.2/wireless-carplay-aa-2.1.0.zip>) |
| SHA-256 | `07c0baee50362bb3b5ac7aafa6a46c39938479497ec28531c6f74ee3a2698446` |
| Author key | `7251ce71-a146-8a1e-958b-dbffc6af7359` |

## Adding your mod

See [Making mods](Making-mods#listing-your-mod): one pull request adds your mod
here and your author key to the trusted list.
