# ASE-CraftSpeed

Speeds up crafting in structures - forges, fabricators, chem benches, replicators, terminals - by hooking UPrimalInventoryComponent.GetCraftingSpeed. Global multiplier with optional per-structure overrides. Player and dino crafting untouched.

For ARK: Survival Evolved (ArkApi 3.56). Private backup of the confirmed-working build.

- [`release`](release): the DLL and configs as running on the servers (webhooks, passwords and tokens blanked).

## How it works
**Commands**
- `craftspeed.reload` (console, admin)

**Main settings** (all in `config.json`, explained in `config-commented.jsonc`)
- `Enabled`: Master switch. False = the plugin does nothing.
- `Multiplier`: Applied to any crafting structure with no specific override below. 1.0 = vanilla, 2.0 = twice as fast.
- `StructureMultipliers`: Per-structure overrides. AN ARRAY, NOT AN OBJECT, DELIBERATELY. nlohmann stores JSON objects in a std::map, which sorts keys alphabetically and destroys the order written. As an object, "forge" would be tested before...
- `DebugLogging`: Logs each structure's real class and the multiplier applied, once per class. Turn on when adding a fragment to confirm it matches something real, then turn off - it is noisy on a busy server.

## Install
Copy the files in [`release`](release) into `ShooterGame/Binaries/Win64/ArkApi/Plugins/CraftSpeed/` and run `plugins.load CraftSpeed` (or restart the server).

## Source code

The source code is kept private. This repo holds the release only.
