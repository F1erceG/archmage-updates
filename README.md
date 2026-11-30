# ArchmageCombatAI — combat assistant for RuneScape: Dragonwilds

An unofficial fan mod (UE4SS Lua) that helps with the combat in **RuneScape: Dragonwilds**. Every feature can be switched on or off on its own in the in-game menu (**F6**).

> **Scope:** made for single-player and private, player-hosted worlds (yours or a friend's). **The mod switches itself off on dedicated servers and secure / vanilla servers.** Jagex's [Community Modding Guidelines](https://legal.jagex.com/docs/policies/runescape-dragonwilds-community-modding-guidelines) forbid cheats in multiplayer or shared play — using it in a friend's world is at your own discretion; only do it when everyone there is fine with it. It only helps against AI enemies and never targets or reads other players. Use at your own risk.

## Features

**Defence**
- Auto block, perfect parry and dodge, timed from the **exact attack timings in the game files** (324 enemy attacks, including the DLC regions)
- Rolls timed into the game's invulnerability window (0.15 – 0.75 s of a roll)
- Dodges projectiles, homing shots, ground waves and damage areas (Imaru, Velgar, Fuzan, Kalphite Queen, Black Knight Titan …)
- Learns any timing it doesn't know yet from **your own** fights and gets better the more you play (every player builds their own data; updates never touch it)

**Attack & runes**
- Hold left click to keep attacking, faster casting, casting while moving
- **Auto runes:** picks the right rune from the enemy's weaknesses and resistances (game data for 197 enemy types) and never uses one the enemy is immune to
- Optional Pokémon-style weakness bonus, water hits that really slow enemies

**Extras**
- Enemy info box above each enemy's head: weakness, chosen rune, how it defends against that enemy
- Auto heal / eat
- Optional: Imaru Necrotic Blast wipe mechanic, weapon balance for over-tier weapons
- **Automatic updates** (verified with a SHA-256 fingerprint, installed when the game closes)

## Install

1. Install **UE4SS** (the mod loader) from its official page: [github.com/UE4SS-RE/RE-UE4SS/releases](https://github.com/UE4SS-RE/RE-UE4SS/releases) (or "UE4SS" on Nexus Mods). Extract it next to `RSDragonwilds-Win64-Shipping.exe`. It isn't bundled here, per Jagex's rule against bundling others' work.
2. Download **ArchmageCombatAI_Installer_x.y.z.zip** from [Releases](../../releases). Close the game, unzip, double-click **Install.bat**.
3. Start the game, load a world, press **F6**.

The installer backs up everything it would replace and records everything it adds, so **Uninstall.bat** puts the game back exactly as it was. Game files and saves are never touched.

## What it changes in gameplay

Combat automation (auto block / parry / dodge, auto rune swap, hold-to-attack, faster casting, casting while moving, auto eat). Optional and off by default: Imaru wipe mechanic, weapon balance. It does not modify game files or saves; the installer only adds the mod folder and records it for a clean uninstall.

## Keys

| Key | |
|---|---|
| **F6** | Mod menu (Defence / Attack / Runes / Extras) |
| **Ctrl + Delete** | Test tools: enemy / boss spawns, teleports, god mode, items, learned data, uninstall. **Warning:** they can break a save (spawned bosses can't be removed) — back up first |
| **Arrow keys** | Move / change inside a menu |

## Updates

Updates arrive automatically (F6 > Extras > Auto Update). Manual: unzip an `ArchmageCombatAI_Update_x.y.z.zip` and run `Update.bat`.

## Credits

- [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) (MIT license)
- RuneScape: Dragonwilds is a trademark of Jagex Ltd. This project is not affiliated with Jagex.
