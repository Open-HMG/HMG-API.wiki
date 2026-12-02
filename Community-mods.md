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
