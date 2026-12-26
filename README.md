![b0rk3d V2 Banner](https://i.ibb.co/nsYcwJ5S/b0rk3d-V2-banner.png)

# b0rk3d V2.8.1 — Dead Eye Edition *(Terminus / HorseMenu fork)*

A powerful, community-driven mod menu for **Red Dead Redemption 2** and **Red Dead Online** by Rockstar Games.
**Strictly for educational purposes.**

Remember: this is based on BETA code and may not function as intended.

> **b0rk3d is always free — never pay for this menu.**

![b0rk3d V2.8.1 Dead Eye Edition menu](images/b0rk3d_V2.8.1_menu.png)

---

## What's in this package

| File / Folder | What it is |
|---|---|
| `b0rk3d.dll` | The menu itself |
| `plumbwicked injector.exe` | PlumbWick3d's command-line injector *(used with permission)* |
| `PWI-RDR2.bat` | One-click launcher — injects `b0rk3d.dll` into `RDR2.exe` |
| `Resources\` | Menu data, Lua scripts, profiles and your settings |
| `NFO.Txt` / `b0rk3d.nfo` | Release notes and keybinds |

The folder is fully self-contained — the dll, injector and `Resources` **must stay together** or nothing loads.

---

## How to

1. Download and unzip this package.
2. Drag the **`b0rk3d_V2.8.1_DEE`** folder onto your Desktop. Keep it whole.
3. Launch Red Dead Redemption 2 and sit at the **MAIN MENU**.
4. Open the folder and run **`PWI-RDR2.bat` as Administrator**.
5. The menu injects. Press **F5** to open it.

### Tips

- Inject at the **main menu**, not while in-game.
- Nothing happens? Right-click `PWI-RDR2.bat` → **Run as administrator** (the game must run as admin too). If the solo-lobby button ever fails, run the game's `Launcher.exe` as administrator.
- Your antivirus may flag the injector. That's normal for this kind of tool — allow it only if you trust the source.
- **AMD GPU users:** try Vulkan. It now *seems* to work on some AMD GPUs.
- **DX12 users:** turn HDR off.

### Notes

- First run writes `settings.json` and `imgui.ini` into `Resources` — that's normal, leave them be.
- Kept profiles in the old `AppData\Roaming\Terminus-b0rk3d` folder from V2.5 and earlier? Move them into `Resources` to keep using them.
- **Updating?** Replace the whole folder, never just a loose dll.

---

## What's new in V2.8.1

- **Lua scripts can save their settings.** Scripts keep their settings in `Resources\scripts\config` and get them back every time they load.
- **Player whitelist** — trusted players are let through the protections instead of being blocked.
- **Outfit Editor**
  - Strip-before-apply options now stay set between sessions
  - Fix for layers clipping through each other, including ponchos
  - **Identify Worn Items** button — logs the names of everything you're wearing
  - Working **wardrobe camera** to orbit and check your outfit
- **Auto-open Doors** now stays on between sessions.
- **Recovery** — debug section removed.

## V2.8 highlights

- **Name Changer — rebuilt:** three clean dropdowns — Color (verified in-game color codes), Style (Bold, Italic, Rockstar icons — WIP) and Test (experimental / GTA-style codes, including a two-line name trick).
- **Solo / Private Lobby — toughened up:** `startup.meta` generation makes its own folder, clears the read-only bit and tells you the exact Windows error if something blocks it.
- **Flaming Hooves — fixed:** properly clears when you swap or hop off your horse.
- **Fully self-contained:** runs straight out of this folder. No more digging through the old AppData folder.
- **Under the hood:** Lua scripts can add real dropdowns and their own toolbar icons, and game patches clean themselves up on unload.

---

## Lua scripts

Drop `.lua` files into `Resources\scripts` and load them from the **LUA Loader** tab. Ready-made scripts, each with its own page:

- [The Conjurer](https://github.com/GrymRpr/b0rk3d-lua-the-conjurer) — floating props out of a puff of smoke
- [Musician](https://github.com/GrymRpr/b0rk3d-lua-musician) — sit and play anywhere, with seat, piano and campfire
- [Frontier Spectacle](https://github.com/GrymRpr/b0rk3d-lua-frontier-spectacle) — fireworks, aura lights, sky and lens toys
- [FW Builder](https://github.com/GrymRpr/b0rk3d-lua-fireworks-builder) — build firework shapes and shows

---

## Update history

<details>
<summary><b>V2.5</b></summary>

- **b0rk3d Chat, Party Time, PTFX Sub Menu, AniSeq Sub Menu, Walking Styles, Lobby Sub Menu, Random RID** — *GrymRpr/GrymsArchive*
- **Name Changer Profile Manager** — *GrymRpr/GrymsArchive* *(base code by PlumbWick3d, used with permission)*
- **Spawn Buggy for Player, BoomPlus Sub Menu, Ping-Pong POP, Beat-N-Kick, Weather, Improved More Info, Quick Posse, GUI Updates** — *GrymRpr/GrymsArchive*
- **Completely Re-Worked Ped Spawner Sub Menu** — *GrymRpr/GrymsArchive*
- **Old DeadEye Plus** — *GrymRpr/GrymsArchive* *(base code by Observed Cat)*
- **Re-Worked Combat Roll, Flyem Cowboy** — *GrymRpr/GrymsArchive* *(originals by Evl Wayz)*
- **Horse Editor / Outfit Editor** — co-created by *GrymRpr/GrymsArchive* & *Evl Wayz*
- **Blip Spoofing, Door Unlock, Anti-DeadEye, Emotes, One Shot Kill, Revive Gun, Delete Gun, Lightning Gun, Animal Spawner Fix** — *Evl Wayz*
- **Collectables Give, American Wild Flower Collection** — *Observed Cat*
- **Command Line Injector** — *PlumbWick3d* *(used with permission)*

</details>

<details>
<summary><b>V2.2</b></summary>

- **Scenario Player** — *evl wayz*
- **One Click Dailys, Train Speed, Old DeadEye Target select** — *GrymRpr/GrymsArchive*

</details>

<details>
<summary><b>V2.1</b></summary>

- Fixes: updated Companion and BodyGuard settings, minor fixes to the variation logic, reverted RemoteBolas.
- Added: Perfect Animal/Pelt option, spawn perfect dead animals, Poodle Fun in Boom Plus, more trains with direction control and delete — *GrymRpr*
- Give the American Wild Flower Collection to others — *Observed Cat*

</details>

<details>
<summary><b>V2 core features</b></summary>

| Area | What's in V2 |
|---|---|
| **GUI** | Modern theming, theme editor/presets, resizable UI, color editor, placement saving, menu toggle (F5/INSERT) |
| **ESP** | Modernized and fixed ESP overlay |
| **Self** | Give all weapons/ammo, searchable animation dictionary, music player improvements |
| **Teleport** | Teleport to Guarma, loading screen/reset toggles |
| **Player** | BoomPlus custom explosions, BeatDown / Beat N Kick, Indian Attack Mode, Ride'em Cowboy |
| **World** | Reworked spawners, legendary presets, Kill'em All, Bodyguard system, last 20 spawned peds |
| **Recovery** | Give American Wild Flower collection |
| **Other** | AniDict.json / MusicDict.json creation for advanced users |

</details>

---

## Credits

**GrymRpr / GrymsArchive** — project lead and fork author (b0rk3d V2)
- Creator of b0rk3d Chat, Party Time, PTFX and AniSeq sub menus, Walking Styles, Lobby sub menu, Random RID, Name Changer Profile Manager, Spawn Buggy for Player, BoomPlus, Ping-Pong POP, Beat-N-Kick, Weather, Old DeadEye Plus, Improved More Info, re-worked Combat Roll and Flyem Cowboy, the re-worked Ped Spawner, Quick Posse and GUI updates
- Co-creator of the Horse Editor / Outfit Editor

**PlumbWick3d**
- The original Name Changer code and the command-line injector *(both used with permission)*
- A special thank-you for serving the mod community and keeping a GTAV / RDR2 Discord server going for 5 years. You and those resources will be truly missed.

**Evl Wayz**
- Created or provided code used in Blip Spoofing, Fly'em Cowboy, Door Unlock, Anti-DeadEye, Emotes, One Shot Kill, Revive Gun, Delete Gun, Lightning Gun, Combat Roll and the Animal Spawner fix
- Co-creator of the Horse Editor / Outfit Editor, and the Scenario Player

**Observed Cat**
- Old DeadEye base code, Collectables Give, American Wild Flower Collection

**MaestroDelFuego**
- Inspiration for the V2 Theme Editor & Preset system

### Community contributors

- **Lucas Kingston** — train identification and in-game naming research
- **GrinchyGG** — `outfit_catalog.json` and in-game naming research
- **Rahhmi** — `outfit_catalog.json` and naming research
- **drg** — updates to AntiCrash, MirrorDefense, RemoteBolas and SpawnTreasureChest

### Libraries, resources & tools

- **[YimMenu / HorseMenu](https://github.com/YimMenu/HorseMenu)** — upstream base framework
- **[Dear ImGui](https://github.com/ocornut/imgui)** — UI framework
- **[Font Awesome 6](https://fontawesome.com)** — icon font
- **[MinHook](https://github.com/TsudaKageyu/minhook)** — hooking library
- **femga / rdr3_discoveries** — RDR2 native research and discoveries
- **Halen84** — ScriptHookRDR2DotNet-V2 / decompiled script research
- All other open-source dependencies and tools used in the build. Thank you to every author and maintainer.

**Special thanks** to all staff and members of the HorseMenu/Terminus and Wicked Menu Discord communities for ideas, bug reports and inspiration.

---

## Support & contact

Contributions are always welcome — submit code, reach out and get involved.

- **Discord:** GrymsArchive
- **YouTube:** [@Grym-b0rk3d](https://www.youtube.com/@Grym-b0rk3d)
- **Buy Me a Coffee:** [buymeacoffee.com/grymsarchive](https://buymeacoffee.com/grymsarchive)
- **Donations:** Venmo @Elijahs_nana21 — supporters can have their name added to the Credits & Donators page in the menu. Everyone gets the same menu: no hidden features for donators. Always free.

---

**"Made with passion, powered by the community, and always evolving."**
