# Installation Guide

Download the latest zip from **[Releases](../../releases)** and extract it first.

You can install Ultimate AI with **Unverum** or completely **manually**.

---

## 1. Main AI Mod *(Required)*

### Option A: Using Unverum *(Easiest)*
1. Open your Unverum `Mods\Dragon Ball Sparking! ZERO\` folder.
2. Copy the **`AIPlus_Ultimate_AI`** folder from `Unverum_Mod\` inside the zip into that folder.
3. Open **Unverum**, check **Ultimate AI**, and launch the game.

### Option B: Manual Install *(No Unverum)*
1. Open your game folder: in Steam, right-click **DRAGON BALL: Sparking! ZERO** → **Manage** → **Browse local files**.
2. Go to `SparkingZERO\Content\Paks\~mods\` *(create the `~mods` folder if it isn't there)*.
3. Copy **these 3 files** from `Unverum_Mod\AIPlus_Ultimate_AI\` inside the zip into `~mods\`:
   - `AIPlus_Ultimate_AI_P.pak`
   - `AIPlus_Ultimate_AI_P.ucas`
   - `AIPlus_Ultimate_AI_P.utoc`
   *(You don't need `mod.json` for a manual install.)*
4. Launch the game from Steam.

> **Manual install note:** If you don't use Unverum, make sure you already have the standard *Sparking! ZERO* mod/signature bypass installed so manual `.pak`/`.utoc` mods load.

---

## 2. Optional Smart Director Add-On *(Recommended)*

Works alongside the main mod to give the CPU better spacing, skill timing, and customizable settings.

1. Make sure you have an ASI loader installed in `<Game Folder>\SparkingZERO\Binaries\Win64\` (for example, **Ultimate ASI Loader**).
2. Copy **both** files from `Optional_Director_ASI\` inside the zip:
   - `UltimateAI_Director.asi`
   - `UltimateAI_Director.ini`
3. Paste them into:
   `<Game Folder>\SparkingZERO\Binaries\Win64\Plugins\`
   *(Create the `Plugins` folder if needed.)*

---

## Updating
1. **Close the game completely** before replacing files.
2. Replace the 3 `AIPlus_Ultimate_AI_P.*` files in `~mods\` (or your Unverum `Mods\` folder).
3. Replace `UltimateAI_Director.asi` and update `UltimateAI_Director.ini` inside `Win64\Plugins\`.

## Uninstalling
- **Main Mod:** Uncheck **Ultimate AI** in Unverum, or delete the 3 `AIPlus_Ultimate_AI_P.*` files from `~mods\`.
- **Smart Director:** Delete `UltimateAI_Director.asi` and `UltimateAI_Director.ini` from `Win64\Plugins\`.
