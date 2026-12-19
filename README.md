<div align="center">

# bxnde-taxi

**Taxi job with a real taximeter — licence document, company garage, NPC fares, player calls and driver levels.**

![version](https://img.shields.io/badge/version-2.0.1-3b82f6?style=for-the-badge) ![FiveM](https://img.shields.io/badge/FiveM-resource-f97316?style=for-the-badge) ![frameworks](https://img.shields.io/badge/frameworks-QBCore%20%2F%20Qbox%20%2F%20ESX-22c55e?style=for-the-badge) ![languages](https://img.shields.io/badge/languages-15-a855f7?style=for-the-badge) ![config](https://img.shields.io/badge/config-in%20game-0ea5e9?style=for-the-badge)

</div>

> [!NOTE]
> This repository is the public documentation of the resource. The resource itself is distributed through the Cfx.re asset escrow; its source code is not public.

Taxi job for FiveM: taximeter and operating licence as items, company garage, NPC fares, player calls and driver levels. There is no config file: everything is set in game on the `/taxiconfig` panel.

## Features

- **Office (NPC)**: buy the taximeter, get and renew the operating licence, new copy of a lost document
- **Taximeter**: works when the item is in the **glovebox** of the vehicle; start, pause, stop, reset; base, km, waiting, minimum and night prices up to the limits you set
- **Fare display** for the driver and every passenger; the server counts the fare and checks the distance
- **Payment**: the passenger gets a window (cash, card or decline, with a time limit)
- **Operating licence document** (item): owner, serial, dates and validity; the validity always comes from the database
- **NPC fares**: pick up a passenger, drive to the destination, get paid by the taximeter, chance of a tip
- **Taxi calls**: players call a taxi, the first driver who accepts gets the call and the GPS route
- **Company garage (NPC)**: company taxi for a deposit, deposit back on return. Vehicle keys and fuel go through bxnde-bridge
- **No false anticheat bans**: bxnde-bridge tells the anticheat for a few seconds when a company taxi is taken out or returned
- **Levels**: XP for every paid fare, money bonus and better tip chance per level, own car from a level you choose
- **Company name** is a setting, it is shown in every window and message
- **Permission per action**: settings, licences, levels. Each rule takes ACE permissions, framework groups and jobs (`police` or `police:2`)
- **Several Discord webhooks**, each with its own name, colour and categories
- **Server side security**: session token on every request, rate limit, payload checks, violations are logged and can kick
- 6 layouts, accent colours and a custom logo
- 15 languages: Hungarian, English, Spanish, German, French, Italian, Portuguese, Polish, Dutch, Turkish, Romanian, Czech, Russian, Swedish, Arabic (missing keys fall back to English)

## Requirements

- [oxmysql](https://github.com/overextended/oxmysql)
- bxnde-bridge 0.25.0 or newer
- A framework: QBCore, Qbox, ESX or qs-core
- An inventory with glovebox access in bxnde-bridge: qs-inventory, ox_inventory or qb-inventory
- OneSync (the company taxi is spawned by the server)

## Installation

1. Put the folder in your resources, for example `resources/[bxnde]/bxnde-taxi`. Keep the folder name.
2. Create the two items in your inventory (the names can be changed in the panel):
   - `taxi_meter`: taximeter, unique, not usable
   - `taxi_license`: operating licence, unique, **usable**
3. `server.cfg`, after the framework, the inventory and bxnde-bridge:
   ```cfg
   ensure oxmysql
   ensure bxnde-bridge
   ensure bxnde-taxi
   ```
4. Open `/taxiconfig` in game. The tables are created by the script: `bxnde_taxi_settings`, `bxnde_taxi_licenses`, `bxnde_taxi_log`, `bxnde_taxi_levels`.

## Commands

| Command | What it does |
|---|---|
| `INSERT` key | Taxi menu from the driver seat (players can change the key in the GTA settings) |
| `/calltaxi [message]` | Call a taxi / cancel the call |
| `/taxinpc` | Ask for an NPC fare / cancel it |
| `/taxiconfig` | Settings |
| `bxnde-taxi:resetperms` | Server console: resets the permissions |

The chat commands can be renamed in the panel. The `bxnde-taxi.admin` ACE always allows everything.

## Server exports

```lua
exports['bxnde-taxi']:GetLicense(target)        -- licence (or nil), valid; target = server id or identifier
exports['bxnde-taxi']:HasValidLicense(target)   -- boolean
exports['bxnde-taxi']:HasMeter(plate)           -- taximeter in the glovebox
exports['bxnde-taxi']:GetMeter(netId)           -- meter state or nil
exports['bxnde-taxi']:GetSettings()             -- copy of the settings
```

## Client exports

```lua
exports['bxnde-taxi']:OpenTaxiMenu()
exports['bxnde-taxi']:OpenOffice()
exports['bxnde-taxi']:GetMeter()
exports['bxnde-taxi']:IsOpen()
exports['bxnde-taxi']:Close()
```

## Events

```lua
-- server
AddEventHandler('bxnde-taxi:server:ridePaid', function(driver, passenger, amount, distance) end)
AddEventHandler('bxnde-taxi:server:npcPaid', function(driver, amount, distance) end)
-- client
AddEventHandler('bxnde-taxi:client:menuOpened', function(view) end)
AddEventHandler('bxnde-taxi:client:menuClosed', function(view) end)
```

Own rules: `server/custom.lua` (`CanStart`, `CanTakeNpc`, `CanTakeCompanyCar`) and `client/custom.lua` (`CompanyCar`).

## Web development

```
cd web && npm ci && npm run dev    # ?view=office | taxi&job | meter&npc=ride | garage | document | bill | config
npm run build
```

---

<div align="center"><sub><b>bxnde</b> · FiveM scripts · no config files, everything in game</sub></div>
