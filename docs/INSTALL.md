# Install Ultimate AI v1.5.0

**Close the game first.** Use PC Steam build `26908194` for offline play only. Download [Core and, optionally, Smart Director V4 from GameBanana](https://gamebanana.com/mods/753773). Extract each ZIP separately. Do not install GitHub's source archives.

**Can't find `Unverum_Mod` or `Optional_Director_ASI`?** Those folders belong to the old v1.4.5 bundle. In v1.5.0, the Core folder and Director files are at the top of their respective ZIPs.

## Upgrading from v1.4.5

Keep your installed Core. Even if your manager shows 1.4.5, the three Core game files are unchanged. If you want V4, download **only the Director**. Back up the old `.asi` and `.ini` together outside the game folder. Replace both, start with the new INI and reapply preferences. Copying the old INI back can leave you on V3.

## Core — choose one method

Open the extracted `ultimateai_core_v150.zip`. Core does not require the Director or its ASI loader.

- **Unverum:** Copy the entire `AIPlus_Ultimate_AI` folder, including `mod.json`, into `Unverum\Mods\Dragon Ball Sparking! ZERO\`. Check that `mod.json` sits directly inside `AIPlus_Ultimate_AI`, not inside a second nested copy. Enable **Ultimate AI** in your selected loadout and launch through Unverum.
- **Manual:** If your game is set up to load manual mods, open Steam → Manage → Browse local files. From `AIPlus_Ultimate_AI`, copy only these three files together into `SparkingZERO\Content\Paks\~mods\` (create `~mods` if needed):
  - `AIPlus_Ultimate_AI_P.pak`
  - `AIPlus_Ultimate_AI_P.ucas`
  - `AIPlus_Ultimate_AI_P.utoc`

Do not install both ways or replace original game files. If switching methods, remove the old manual copy or disable the old loadout first.

## Smart Director V4 — optional

1. Install Core first. Make sure a compatible ASI loader is installed for `SparkingZERO\Binaries\Win64\`.
2. Extract `ultimateai_director_optional_v150.zip`. Copy **both** `UltimateAI_Director.asi` and `UltimateAI_Director.ini` into `SparkingZERO\Binaries\Win64\Plugins\` (create `Plugins` if needed). Neither file goes into Unverum or `~mods`.
3. Start with the included INI. To turn off just the Director's help with transformations and fusions, set `allow_transforms=0` under `[Director]`. This leaves Core in place. [Settings and reset file](DIRECTOR_SETTINGS.md). Restart the game after edits.

## How can I tell if it's working?

There is **no Ultimate menu option or activation indicator in 1.5.0**. Check for one enabled Core copy. For V4, check the Steam build, loader, matching plugin and INI, `[Director] enabled=1`, and `[NeuralNet] residual=1` and `model=4`. Those checks confirm the setup, not which AI ran in a match. A single transformation, win or loss is not proof.

If a modded fighter won't transform, compare with a stock fighter that has an available form, first using Core alone. A custom fighter needs its own valid form links. Compatibility varies by character and mod combination. When asking for help, include the build, installation method, active mods, fighters and whether the issue also happens without the Director.

## Remove or roll back

Close the game. For Core alone, remove only `UltimateAI_Director.asi` and `UltimateAI_Director.ini` from `Plugins`. To roll back the Director, restore its matching backup pair. To remove the mod entirely, remove the Director pair first, then disable Ultimate AI in Unverum or remove just the three manual files above. Leave other mods and shared loaders alone.
