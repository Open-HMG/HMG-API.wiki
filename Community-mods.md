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
| Version | 1.0.1 |
| Cars | tcc803x head units |
| HMG-API | \>=1.0.0 |
| License | AGPL-3.0 |
| Repository | <https://github.com/Open-HMG/hmgapi-adb> |
| Download | [adb-1.0.1.zip](<https://github.com/Open-HMG/hmgapi-adb/releases/download/v1.0.1/adb-1.0.1.zip>) |
| SHA-256 | `04198ed3955a0ada9af913a1fcbe5c3c49103e4698b6f408be6f332358423041` |
| Author key | `7251ce71-a146-8a1e-958b-dbffc6af7359` |

## Battery Watchdog

Keeps an eye on the 12V battery: logs its charge on every drive, shows drives and parked drops, and warns on the car's screen when it runs low or drains fast. Read-only: it never sends anything to the car.

| | |
|---|---|
| By | zpoon |
| Version | 0.8.0 |
| Cars | any car HMG-API supports |
| HMG-API | \>=1.1.0 |
| License | MIT |
| Repository | <https://github.com/zpoon/gen5w-BatteryWatchdog> |
| Download | [battery-watchdog-0.8.0.zip](<https://github.com/zpoon/gen5w-BatteryWatchdog/releases/download/v0.8.0/battery-watchdog-0.8.0.zip>) |
| SHA-256 | `1bd75b43e1260df5b3cc98c80040a3eeb9f99ca1cd61f4ca4ebec10cbdd8d728` |
| Author key | `49624245-2eef-8b12-b385-823361d61309` |

## Comfort & Startup

Automatic multi-tier cold-start seat & steering wheel warming, summer seat ventilation, Metric \(°C\) & Imperial \(°F\) vehicle unit support, automatic front-passenger occupancy & late-boarding detection, trim-aware seat option detection, rear seat policies, and startup notice dismissal.

| | |
|---|---|
| By | lemoyneiv |
| Version | 1.1.8 |
| Cars | any car HMG-API supports |
| HMG-API | \>=1.0.0 |
| License | AGPL-3.0 |
| Repository | <https://github.com/lemoyneiv/hmgapi-comfort> |
| Download | [hmgapi-comfort-1.1.8.zip](<https://github.com/lemoyneiv/hmgapi-comfort/releases/download/v1.1.8/hmgapi-comfort-v1.1.8.zip>) |
| SHA-256 | `80496cd34e42f43577f07498442e7e287f85bd407cf5e5cf867d930a63fa2e05` |
| Author key | `28ad71e0-07c0-8e61-8bf3-380cc71f9280` |

## EV routing for Android Auto \(E-GMP\)

Needs the Wireless CarPlay \+ Android Auto mod. Google Maps EV routing: battery, charge curves, EV plugs, DC preconditioning. Built for E-GMP; other EVs learn over a few drives. The combined EV routing mod \(Android Auto and CarPlay in one\) comes as an update of this entry.

| | |
|---|---|
| By | willemcvu, AwsomeFox |
| Version | 0.8.4 |
| Cars | NEEV, NEEV23, NEEV23SE, CVEV, CEEV, OSEV, SG2EV, SG225EV, DE20EV, DE22EV, DEEVPBV, SK3EV, SK3EV21, SK3EV22, AEPEEV |
| HMG-API | \>=1.0.0 |
| License | AGPL-3.0 |
| Repository | <https://github.com/Open-HMG/projection-ev-routing> |
| Download | [egmp-aa-ev-0.8.4.zip](<https://github.com/Open-HMG/projection-ev-routing/releases/download/v0.8.4/egmp-aa-ev-0.8.4.zip>) |
| SHA-256 | `fa801c51b6faa1d77c85fa9ed9e3f242574047aa471b5dc13a8e05ab803b6271` |
| Author key | `839375d3-8aea-884a-a9e9-c79964fe5d88` |

## EV routing for Android Auto \(E-GMP\), standalone

Wired or the car's own wireless Android Auto. Google Maps EV routing: battery, charge curves, EV plugs, DC preconditioning. Built for E-GMP; other EVs learn as they go. To move to the combined EV routing mod \(egmp-aa-ev, Android Auto and CarPlay in one\), remove this one first: the two can't be installed together.

| | |
|---|---|
| By | willemcvu, AwsomeFox |
| Version | 0.8.4 |
| Cars | NEEV, NEEV23, NEEV23SE, CVEV, CEEV, OSEV, SG2EV, SG225EV, DE20EV, DE22EV, DEEVPBV, SK3EV, SK3EV21, SK3EV22, AEPEEV |
| HMG-API | \>=1.0.0 |
| License | AGPL-3.0 |
| Repository | <https://github.com/Open-HMG/projection-ev-routing> |
| Download | [egmp-aa-ev-standalone-0.8.4.zip](<https://github.com/Open-HMG/projection-ev-routing/releases/download/v0.8.4/egmp-aa-ev-standalone-0.8.4.zip>) |
| SHA-256 | `82799a6936a6ce7973a0f5b48186b9d45e140ba50d51123eceb84f1e084f7976` |
| Author key | `839375d3-8aea-884a-a9e9-c79964fe5d88` |

## Gen5W Basic Seat Comfort

Each time the car starts, reads the outside temperature: at or below your heat temperature the front seat heat goes on with the steering wheel heat; at or above your cooling temperature the seat ventilation goes on; in between, nothing. Each has a level you pick: Low, Medium or High \(default High\). Steering wheel heat too and Passenger seat too, °F or °C, and what the seats and wheel are doing now and the outside temperature on its screen. Uses HMG-API's vehicle readings and seat commands \(allow them in the HMG-API app\). Open it from the Basic Seat Comfort tile in the app menu.

| | |
|---|---|
| By | DeFlight, LLC |
| Version | 1.2.4 |
| Cars | any car HMG-API supports |
| HMG-API | \>=1.0.0 |
| License | MIT |
| Repository | <https://github.com/DeFlight/gen5w-basic-seats-comfort> |
| Download | [gen5w-basic-seats-comfort-1.2.4.zip](<https://github.com/DeFlight/gen5w-basic-seats-comfort/releases/download/V1.2.4/gen5w-basic-seats-comfort-v1.2.4.zip>) |
| SHA-256 | `8fdad16dfcf05bbfcff0a63fde88bb73cd9f124f829a733fed64c6f4d66e43d6` |
| Author key | `f1154a64-b4d2-81b9-b45c-e791b3200a46` |

## Gen5W Button Mapper

Choose what each button's press and hold do: a CarPlay or Android Auto screen or key, a car screen or any app on the car, the car's Home or Back, or Default \(what the car does\). MAP, NAV, MEDIA, RADIO, PHONE, SETUP, HOME, SEEK, TUNE, MODE, CALL, VOICE, MUTE, POI, CONNECT and the ☆ ★ buttons, whichever the car has. CarPlay and Android Auto choices work only while that phone is connected; otherwise the button does what the car does. Set it up from the Button Mapper tile in the app menu. Each of the car's profiles \(Profile 1, Profile 2, Guest\) has its own buttons and they switch with the car. Three presses of NAV within 1.5 s each still open NEMESIS Manager.

| | |
|---|---|
| By | DeFlight, LLC |
| Version | 1.2.1 |
| Cars | any car HMG-API supports |
| HMG-API | \>=1.0.0 |
| License | MIT |
| Repository | <https://github.com/DeFlight/hmgapi-gen5w-button-mapper> |
| Download | [gen5w-button-mapper-1.2.1.zip](<https://github.com/DeFlight/hmgapi-gen5w-button-mapper/releases/download/V1.2.1/gen5w-button-mapper-v1.2.1.zip>) |
| SHA-256 | `ede84c915e219f63e9057dc98a3600cb1ab125250f74999ef258d3c407196afa` |
| Author key | `f1154a64-b4d2-81b9-b45c-e791b3200a46` |

## Gen5W Split Screen Blocker

Removes the right-hand split screen, its slide-out tab and its pop-ups from every screen, including over CarPlay and Android Auto. To turn it off: in HMG-API, open Mods, pick Gen5W Split Screen Blocker, switch it off and tap Apply changes. The split screen comes back at the next screen change, even if HMG-API shows Restart needed. To turn it back on: switch it on, tap Apply changes, then tap Restart unit. Finds what it needs in each car's own split-screen app, so it isn't tied to one car or software version; anything it can't find on a car is left alone and named in its log.

| | |
|---|---|
| By | DeFlight, LLC |
| Version | 1.2.0 |
| Cars | any car HMG-API supports |
| HMG-API | \>=1.0.0 |
| License | MIT |
| Repository | <https://github.com/DeFlight/hmgapi-gen5w-split-screen-blocker> |
| Download | [gen5w-split-screen-blocker-1.2.0.zip](<https://github.com/DeFlight/hmgapi-gen5w-split-screen-blocker/releases/download/V1.2.0/gen5w-split-screen-blocker-v1.2.0.zip>) |
| SHA-256 | `2f7893a524c6988e0d96a61133f2016739f7412108dec5c475a0cccb5f3e7ea1` |
| Author key | `f1154a64-b4d2-81b9-b45c-e791b3200a46` |

## Home Screen Tile Manager

Show or hide stock system apps and mod packages on the Gen5W home screen and menu editor while leaving blank spaces intact, collapse empty spaces on demand, launch stock Edit Home Icons, and automatically back up and restore hidden tiles.

| | |
|---|---|
| By | lemoyneiv |
| Version | 1.0.7 |
| Cars | any car HMG-API supports |
| HMG-API | \>=1.0.0 |
| License | AGPL-3.0 |
| Repository | <https://github.com/lemoyneiv/hmgapi-tile-manager> |
| Download | [hmgapi-tile-manager-1.0.7.zip](<https://github.com/lemoyneiv/hmgapi-tile-manager/releases/download/v1.0.7/hmgapi-tile-manager-v1.0.7.zip>) |
| SHA-256 | `2f5329152d874fedee9a9c537cc141e6f8f31a5653458fc01a684161f6ad4ea2` |
| Author key | `28ad71e0-07c0-8e61-8bf3-380cc71f9280` |

## NEMESIS in the app menu

Adds NEMESIS Manager to the all-apps menu, and offers it as a star key action.

| | |
|---|---|
| By | VysseCodes |
| Version | 1.1.0 |
| Cars | any car HMG-API supports |
| HMG-API | \>=0.1.0 \<1.2.0 |
| License | AGPL-3.0 |
| Repository | <https://github.com/Open-HMG/hmgapi-nemesis-shortcut> |
| Download | [nemesis-shortcut-1.1.0.zip](<https://github.com/Open-HMG/HMG-API/releases/download/v1.0.2/nemesis-shortcut-1.1.0.zip>) |
| SHA-256 | `44b35831370faa87d2b561fe246878da61edff9bef5b957f1c2b3866417c4816` |
| Author key | `7251ce71-a146-8a1e-958b-dbffc6af7359` |

## Per-source volume

Remember volume separately for each media source \(FM, AM, Bluetooth, Android Auto, CarPlay...\) on builds that link them to the same volume.

| | |
|---|---|
| By | AMDHome |
| Version | 1.0.0 |
| Cars | any car HMG-API supports |
| HMG-API | \>=0.1.0 |
| License | AGPL-3.0 |
| Repository | <https://github.com/AMDHome/hmgapi-per-source-volume> |
| Download | [per-source-volume-1.0.0.zip](<https://github.com/AMDHome/hmgapi-per-source-volume/releases/download/v1.0.0/per-source-volume-1.0.0.zip>) |
| SHA-256 | `bf7c4fd98107cf6ef7bf87773e17eccb6ce7f8669cc01fe876c7ff6015f6cef2` |
| Author key | `654180e6-0ac7-8376-8912-fc9faa99378b` |

## Wireless CarPlay \+ Android Auto

Wireless CarPlay and Android Auto on the head unit's hotspot, with turn-by-turn on the cluster and HUD.

| | |
|---|---|
| By | VysseCodes |
| Version | 2.2.0 |
| Cars | CVEV, NEEV, NEEV23, NEEV23SE, CEEV, NQ5HEV · USA · 260507 · needs hmgapi.wifi; NEEV, NEEV23, NEEV23SE · USA · 260903 · needs hmgapi.wifi; NEEV · CAN · 260903 · needs hmgapi.wifi; CVEV, NEEV · CAN · 260206 · needs hmgapi.wifi; CEEV · CAN · 260206 · needs hmgapi.wifi; CEEV · USA · 260903 · needs hmgapi.wifi; CEEV · CAN · 260903 · needs hmgapi.wifi; CN7NPE · USA · 260903 · needs hmgapi.wifi; AEPEEV, AEPEHEV, AEPEPHEV, CN7, CN723, CN7HEV, CN7HEV23, DN8, DN822, DN822HEV, DN823, DN823HEV, DN8HEV, JSN, LX2, OSEV, OSPE, OSPE23, QX21, TM23, TMFL, TMHEV, TMHEV23, TMPHEV, TMPHEV23 · USA · 260507 · needs hmgapi.wifi; AEPEEV, AEPEHEV, AEPEPHEV, CN7, CN723, CN7HEV, CN7HEV23, DN8, DN822, DN822HEV, DN823, DN823HEV, DN8HEV, JSN, LX2, OSEV, OSPE, OSPE23, QX21, TM23, TMFL, TMHEV, TMHEV23, TMPHEV, TMPHEV23 · CAN · 260206 · needs hmgapi.wifi; AEPEEV, AEPEHEV, AEPEPHEV, CN7, CN723, CN7HEV, CN7HEV23, DN8, DN822, DN822HEV, DN823, DN823HEV, DN8HEV, JSN, LX2, OSEV, OSPE, OSPE23, QX21, TM23, TMFL, TMHEV, TMHEV23, TMPHEV, TMPHEV23 · USA · 260903 · needs hmgapi.wifi; AEPEEV, AEPEHEV, AEPEPHEV, CN7, CN723, CN7HEV, CN7HEV23, DN8, DN822, DN822HEV, DN823, DN823HEV, DN8HEV, JSN, LX2, OSEV, OSPE, OSPE23, QX21, TM23, TMFL, TMHEV, TMHEV23, TMPHEV, TMPHEV23 · CAN · 260903 · needs hmgapi.wifi; CKPE, CKPE23, DE20EV, DE22EV, DE22HEV, DE22PHEV, DEPEHEV, DEPEPHEV, DL3, DL322, MQ4, MQ422, MQ422HEV, MQ4HEV, MQ4PHEV, ON, ON22, SK3, SK322, SK3EV, SK3EV22, SP2, SP222, YGPE · USA · 260507 · needs hmgapi.wifi; CKPE, DE20EV, DE22EV, DE22HEV, DE22PHEV, DEPEHEV, DEPEPHEV, DL322, DL3, MQ422, MQ422HEV, MQ4, MQ4HEV, MQ4PHEV, ON22, ON, SK322, SK3, SK3EV22, SK3EV, SP222, SP2, YGPE · CAN · 260206 · needs hmgapi.wifi; CKPE, CKPE22, DE20EV, DE22EV, DE22HEV, DE22PHEV, DEEVPBV, DEPEHEV, DEPEPHEV, DL3, DL322, DL3HEV, DL3HEV22, HMPE2, JAPE, JAPE22, MQ4, MQ422, MQ422HEV, MQ4HEV, ON, SK3, SK321, SK3EV, SK3EV21, SK3EV22, SP2, SP221, SP222, TAM, TAM22, YGPE, YGPEHEV · KOR · 260902 · needs hmgapi.wifi; CEEV · USA · 260206 · needs hmgapi.wifi; CN7PE · USA · 260507 · needs hmgapi.wifi; BDPE, KA4, NQ5, NQ5HEV, NQ5PHEV, ONPE, SG2EV, SG2HEV, SG2PHEV, SK3EPE, SK3PE, SP2PE · CAN · 260206 · needs hmgapi.wifi |
| HMG-API | \>=1.1.0 |
| License | AGPL-3.0 |
| Repository | <https://github.com/Open-HMG/hmgapi-wireless-cp-aa> |
| Download | [wireless-carplay-aa-2.2.0.zip](<https://github.com/Open-HMG/hmgapi-wireless-cp-aa/releases/download/v2.2.0/wireless-carplay-aa-2.2.0.zip>) |
| SHA-256 | `382ed2f40d96a0e20fb1be7535037295169ebbe68a5af3ff69049520a359b727` |
| Author key | `7251ce71-a146-8a1e-958b-dbffc6af7359` |

## Adding your mod

See [Making mods](Making-mods#listing-your-mod): one pull request adds your mod
here and your author key to the trusted list.
