<div align="center">

<img src="images/forevercore-banner.png" alt="ForeverCore - Massive Battlegrounds" width="860">

# Massive Battlegrounds

**Up to 40 against 40 in Warsong Gulch and Arathi Basin.**

![Status](https://img.shields.io/badge/status-beta-E9B95C)
![For](https://img.shields.io/badge/for-ForeverCore-0078D6)
![License](https://img.shields.io/badge/license-GPL--2.0-8E6CC8)

</div>

Two classic battlegrounds, four times the chaos. Alterac Valley already takes 40 a side; its minimum to start can be set too.

An optional module for [ForeverCore](https://github.com/Karrz1/ForeverCore), a server for WoW Forever.

## What it does

| | | |
|---|---|---|
| 🏹 | **Warsong Gulch** | Up to 40 players per team instead of 10 |
| 🚩 | **Arathi Basin** | Up to 40 players per team instead of 15 |
| 🤖 | **Bots join in** | With PlayerbotV2, bots fill a match up to the new team size |
| 🔧 | **Changes at once** | `.reload config` is enough after a change |

## What it needs

- A ForeverCore source with the small core hooks of this module, until ForeverCore includes them: [battleground-team-size](https://github.com/OxideGer/ForeverCore/tree/hooks/battleground-team-size)
- With PlayerbotV2: the branch [battleground-fill-40](https://github.com/OxideGer/ForeverCore/tree/bots/battleground-fill-40), or bots fill only 36 places a side
- No other module, no add-on and no database changes

## Install

1. In your ForeverCore source folder, get the module:

   ```
   git clone https://github.com/OxideGer/ForeverCore-MassiveBattlegrounds.git src/modules/MassiveBattlegrounds
   ```

2. Configure with the module and build the worldserver:

   ```
   cmake -DBUILD_MASSIVE_BATTLEGROUNDS=1 ...
   ```

3. In `worldserver.conf.d`, rename `massive_battlegrounds.conf.dist` to `massive_battlegrounds.conf` and set:

   ```ini
   MassiveBattlegrounds.Enable = 1
   ```

Maximum and minimum of each battleground are in the same file.

## State

Tested with bots and with the game client on a beta server. Not tested: a full match with 80 real players.

- Warsong Gulch with 40 bots a side can end in a stalemate: in one test nobody led after 23 minutes
- When about 80 bots log in at once, the server can pause for 0.5 to 2 seconds

## More details

- [MassiveBattlegrounds](docs/DETAILS.md)

The notes in the module folders come from the ForeverCore source. Where they differ about testing, this page is newer.

## Credits and license

Made by Tempritscher (OxideGer) with the help of Claude Code.

Licensed under the [GNU General Public License, version 2](LICENSE), like TrinityCore and ForeverCore.

<sub>An unofficial fan project. Not affiliated with or endorsed by Blizzard Entertainment. World of Warcraft is a trademark of Blizzard Entertainment, Inc.</sub>
