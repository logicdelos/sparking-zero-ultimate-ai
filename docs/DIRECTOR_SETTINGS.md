# Smart Director Settings (`UltimateAI_Director.ini`)

These settings apply to the optional **v1.5.0 Director**, not Core. Start with the INI from `ultimateai_director_optional_v150.zip`. Open `SparkingZERO\Binaries\Win64\Plugins\UltimateAI_Director.ini` in Notepad. For switches, use `1` for ON and `0` for OFF. Save and restart the game.

## Which control should I change?

| Goal | Edit in the existing section | What stays on |
|---|---|---|
| Enable V4 assistance | `[Director]` → `enabled=1`; `[NeuralNet]` → `residual=1`, `model=4` | Core and the Director rules. Other settings keep their existing values. |
| Keep the rules but turn off neural assistance | `[NeuralNet]` → `residual=0` | Core and enabled Director rules. |
| Turn off Director help with transformations and fusions | `[Director]` → `allow_transforms=0` | Core, the game's own decisions and other enabled Director features. |
| Disable the Director | `[Director]` → `enabled=0` | Core. To unload the plugin entirely, [remove the Director pair](INSTALL.md#remove-or-roll-back). |

`allow_transforms=0` stops the Director's assistance with both transformations and fusions. It **does not** undo Core changes, restore vanilla behavior, prevent all transformations or guarantee compatibility with another mod. There is no HP trigger, cooldown slider or transformation profile selector in v1.5.0.

---

## `[Director]` Toggles

| Setting | Default | What It Does |
|---|---|---|
| `enabled` | `1` | Master switch for the Smart Director (`0` disables it). |
| `allow_transforms` | `1` | Set to `0` to disable the Director's assistance with both transformations and fusions. |
| `fix_chase_change` | `1` | Fixes Chase Change tag-in bugs and prevents wasted mid-KO tag chases. |
| `enable_tech_swaps` | `1` | Lets the CPU upgrade into sharper combo extensions and defensive reactions. |
| `air_tech_swap` | `0` | Extra mid-air dash follow-ups (off by default). |
| `sparking_boost_swap` | `1` | Helps the CPU trigger Sparking! more reliably instead of stalling mid-charge. |
| `neutral_form_inject` | `1` | Lets characters transform during clean openings *(automatically off if `allow_transforms=0`)*. |
| `fusion_routes` | `1` | Smarter Fusion / Potara decisions based on team HP and stock *(automatically off if `allow_transforms=0`)*. |
| `fusion_slot_keys` | `1` | Helps the CPU pick the right Fusion / Potara option *(off if `allow_transforms=0`)*. |
| `habit_failure_adapt` | `1` | Adapts when an approach keeps getting blocked or countered. |
| `level_prob_hook` | `1` | Adjusts spacing and Ki choices to fit the situation and CPU level. |

---

## `[CoPilot]` Toggles

| Setting | Default | What It Does |
|---|---|---|
| `kit_skills` | `1` | Uses unblockable attacks against guard and times defensive Blast Skills (like Explosive Wave) properly. |

---

## `[NeuralNet]` (Smart Assist)

Guides the CPU's choices live based on distance, equipped skill ranges, and equipped capsules — without overriding your Strategy style or safety checks.

| Setting | Default | What It Does |
|---|---|---|
| `residual` | `1` | Turn Smart Assist ON (`1`) or OFF (`0`). |
| `gain` | `16` | How strongly Smart Assist nudges decisions (`0`–`30`). |
| `max_delta` | `10` | Maximum limit on how far Smart Assist can shift any choice (`0`–`20`). |
| `model` | `4` | V4 is the v1.5.0 default. Reusing a V3 settings file can keep the previous model selected. |

**Neural assistance examples** (keep `model=4`; these do not switch off Core or the Director rules):
- **Neural assistance off:** `residual=0`
- **Light:** `residual=1`, `max_delta=8`, `gain=8`
- **Default:** `residual=1`, `max_delta=10`, `gain=16`
- **Strong:** `residual=1`, `max_delta=14`, `gain=22`

---

## Restore the shipped v1.5.0 INI

Back up your INI, then replace its contents with the block below. Restart the game. This also resets `allow_transforms` to `1`.

```ini
[Director]
enabled=1
; Set this to 0 if another mod controls transformations and fusions.
allow_transforms=1
fix_chase_change=1
enable_tech_swaps=1
air_tech_swap=0
sparking_boost_swap=1
neutral_form_inject=1
fusion_routes=1
fusion_slot_keys=1
habit_failure_adapt=1
level_prob_hook=1

[CoPilot]
kit_skills=1

[NeuralNet]
model=4
residual=1
max_delta=10
gain=16
```
