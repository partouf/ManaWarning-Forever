# ManaWarning-Forever

A WoW: Forever version of **ManaWarning**, made by the same author.

CurseForge: https://www.curseforge.com/wow/addons/manawarning-forever

## Original project & credit
- **ManaWarning** (retail), by Partouf (formerly "Kwast of Aszune")
  - CurseForge: https://www.curseforge.com/wow/addons/manawarning
  - Source: https://github.com/partouf/ManaWarning
- **ManaWarning-Classic**, by Partouf
  - CurseForge: https://www.curseforge.com/wow/addons/manawarning-classic
  - Source: https://github.com/partouf/ManaWarning-Classic

All three projects have the same author and are owned by the same CurseForge account (partouf). Both original projects are released as **Public Domain**, and so is this one.

## How it differs from the original
- **Reactive instead of proactive:** on WoW: Forever, addons can't read mana, health and power values (they're "secret"), so warnings like "below N% mana" can't work. Instead, ManaWarning-Forever reacts when the game itself reports that you're out of mana (for example, a cast blocked with "Not enough mana").
- **No potion/health tracking:** those features depend on the same hidden values, so they're removed.
- **No /say announce:** WoW: Forever blocks it. Warnings go to yourself and, if you choose, to party, raid or instance chat.
- **Flood protection:** a cooldown between repeat warnings and a cap on warnings per combat.
- Only loads on WoW: Forever.

## License
Public Domain.
