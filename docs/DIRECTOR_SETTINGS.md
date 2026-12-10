# Smart Director Settings (`UltimateAI_Director.ini`)

Open `SparkingZERO\Binaries\Win64\Plugins\UltimateAI_Director.ini` in Notepad to customize how the optional Director behaves. Use `1` for ON and `0` for OFF, save the file, and restart the game.

> **Using another transformation mod?** Set **`allow_transforms=0`** under `[Director]` so Ultimate AI leaves transformations and fusions completely untouched.

---

## `[Director]` Toggles

| Setting | Default | What It Does |
|---|---|---|
| `enabled` | `1` | Master switch for the Smart Director (`0` disables it). |
| `allow_transforms` | `1` | Set to `0` to leave transformations and fusions completely untouched (recommended when pairing with transform mods). |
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
| `model` | `3` | Assist version (`3` = latest distance + skill + capsule assist, `2` = older version). |

**Quick Presets:**
- **Off:** `residual=0`
- **Light:** `residual=1`, `max_delta=8`, `gain=8`
- **Default:** `residual=1`, `max_delta=10`, `gain=16`
- **Strong:** `residual=1`, `max_delta=14`, `gain=22`

---

## Default File (Copy/Paste Reset)

```ini
[Director]
enabled=1
; Set allow_transforms=0 if you use another transformation mod and want transformations/fusions untouched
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
model=3
residual=1
max_delta=10
gain=16
```
