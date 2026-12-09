# Console Commands

LAB Plus can be controlled from the **DOOM Eternal console**, as well as from its own windows. This page lists the regular user-facing LAB Plus console commands and cvars, including the LAB speedometer commands.

## Before you start

![Built-in Help window showing LAB Plus console commands](images/07-help-commands.png)

*Click **Help (1)** and open the **Commands tab (2)**. Use **Close (3)** to return to LAB Plus.*

- Start DOOM Eternal through **LAB Plus**.
- For the research-side `labplus_` commands and cvars, enable **Meathook in DESRU → Cheats** before launching the game.
- Where a command takes **0/1**, `1` turns the feature on and `0` turns it off.
- Changes to settings are reflected in LAB Plus and can be made while the game is running.
- Type `labplus_commands_list` in the console for the available LAB Plus command list.

## Queries and toggles

A **cvar** stores a value; an **action command** performs an operation. Their no-argument behavior differs.

Binary native cvars support the standard engine syntax:

```text
toggle labplus_viewer_show
bind x "toggle labplus_viewer_show"
```

`toggle` comes **before** the cvar name; it is not a value after it. Binary value completion offers `0` and `1`. Numeric controls and parameterized actions are not automatically toggleable.

Entering a cvar without arguments shows its current value, factory default and description. Saved preferences are current values, not replacement factory defaults. Actions missing required parameters show their own description and syntax; intentional zero-argument actions and read-only queries retain their documented behavior.

## Collision Viewer and research display

| Command | Value / arguments | What it does |
| --- | --- | --- |
| `labplus_viewer_show` | `0 or 1` | Enable/disable Collision Viewer |
| `labplus_shots_show` | `0 or 1` | Show/hide geometry that blocks projectiles |
| `labplus_collision_show` | `0 or 1` | Show/hide world collision |
| `labplus_triggers_show` | `0 or 1` | Show/hide triggers |
| `labplus_walls_show` | `0 or 1` | Show/hide invisible walls |
| `labplus_inspector_show` | `0 or 1` | Show/hide Volume inspector |
| `labplus_disabled_volumes_show` | `0 or 1` | Show/hide disabled volumes |
| `labplus_volume_history_show` | `0 or 1` | Show/hide recent volume changes |
| `labplus_viewer_fill` | `0 or 1` | Outlines (0) or Filled (1) |
| `labplus_viewer_distance` | `20 to 200` | Set view distance in metres |
| `labplus_path_show` | `0 or 1` | Show/hide the recorded research path |
| `labplus_player_show` | `0 or 1` | Show/hide the player's collider |
| `labplus_surface_show` | `0 or 1` | Show/hide the Support plane HUD |
| `labplus_attempts_show` | `0 or 1` | Show/hide compared movement paths |
| `labplus_encounters_show` | `0 or 1` | Show/hide Active encounters HUD |

**Examples:**

```text
labplus_viewer_show 1
labplus_collision_show 1
labplus_triggers_show 0
labplus_viewer_fill 0
labplus_viewer_distance 60
labplus_inspector_show 1
```

## Research, HUD and Saves commands

| Command | Value / arguments | What it does |
| --- | --- | --- |
| `labplus_commands_list` | `—` | Show available LAB Plus console commands and cvars |
| `labplus_ai_freeze` | `0 or 1; omit to query` | Request global AI freeze or restoration |
| `labplus_ai_freeze_status` | `—` | Report requested and observed freeze state, current AI values and tracked originals |
| `labplus_encounters_list` | `—` | Print the active encounter list |
| `labplus_enemies_show` | `0 or 1` | Show/hide the enemy health HUD |
| `labplus_enemy_hp_bars_show` | `0 or 1` | Show/hide enemy HP bars above enemies |
| `labplus_timers_show` | `0 or 1` | Show/hide gameplay countdowns |
| `labplus_techs_show` | `0 or 1` | Show/hide speedrun technique status |
| `labplus_debughud_scale` | `0.5 to 3` | Set in-game research text size; no value queries current size |
| `labplus_record` | `0 or 1` | Record research samples (1) or stop recording (0) |
| `labplus_recording_start` | `—` | Start or resume recording a research timeline |
| `labplus_recording_stop` | `—` | Stop research timeline recording |
| `labplus_recording_clear` | `—` | Start a new research session |
| `labplus_markers_add` | `text` | Add a named marker to the current recording |
| `labplus_trigger_set` | `class [0 or 1]` | Query visibility of one exact trigger class, or show/hide it with 0/1 |
| `labplus_position_show` | `0 or 1` | Show or hide player coordinates in the Debug HUD |
| `labplus_angles_show` | `0 or 1` | Show or hide player view angles in the Debug HUD |
| `labplus_load_last_save` | `—` | Reload the last successfully loaded LAB Plus archive for the current Steam account, game patch and campaign |

**Examples:**

```text
labplus_enemies_show 1
labplus_enemy_hp_bars_show 1
labplus_timers_show 1
labplus_debughud_scale 1.5
labplus_recording_start
labplus_markers_add Bridge approach
labplus_recording_stop
labplus_load_last_save
```

For `labplus_trigger_set`, replace `class` with an exact trigger class name shown in **Viewer → Triggers → Types**, followed by `0` or `1`.

Load an archive from **Saves** before using `labplus_load_last_save`. You can enter the command in the console or bind it to an in-game key.

## LAB speedometer commands

These are the LAB controls also available in the standalone [LAB app](https://github.com/IlyaTsyganov/LAB), but inside LAB Plus their command names use `labplus_` rather than `lab_`.

| Command | Value / arguments | What it does |
| --- | --- | --- |
| `labplus_speedometer_show` | `0/1 [current\|landing\|vertical]` | Main speedometer switch, or one selected meter |
| `labplus_speedometer_landing_show` | `0/1` | Show/hide the Landing meter |
| `labplus_speedometer_vertical_show` | `0/1` | Show/hide the Vertical meter |
| `labplus_speedometer_sign_vertical` | `0/1` | Use a +/− direction sign for vertical speed |
| `labplus_speedometer_x_pos` | `pixels [current\|landing\|vertical]` | Horizontal text position; omit meter to change all three |
| `labplus_speedometer_y_pos` | `pixels [current\|landing\|vertical]` | Vertical text position; omit meter to change all three |
| `labplus_speedometer_size` | `0.1–10 [current\|landing\|vertical]` | Speedometer text size; omit meter to change all three |
| `labplus_speedometer_color` | `R G B [current\|landing\|vertical]` | RGB color channels 0–255; omit meter to change all three |
| `labplus_lowhptintopacity` | `0–100` | Adjust low-health red screen opacity |

**Examples:**

```text
labplus_speedometer_show 1
labplus_speedometer_size 1.5 current
labplus_speedometer_x_pos 200 current
labplus_speedometer_color 138 213 233 vertical
labplus_speedometer_sign_vertical 1
labplus_lowhptintopacity 35
```

For meter-specific commands, use `current` (Horizontal), `landing`, or `vertical`. Leaving out the meter name changes all three where supported.

You can enter a LAB speedometer command **without any arguments** to see its current value and usage.

## Alternative command names

The following alternative names refer to the same controls.

| Alternative command | Same as |
| --- | --- |
| `labplus_help` | labplus_commands_list |
| `labplus_encounters` | labplus_encounters_list (without a value) or encounter HUD toggle (0/1) |
| `labplus_viewer` | labplus_viewer_show |
| `labplus_triggers` | labplus_triggers_show |
| `labplus_collision` | labplus_collision_show |
| `labplus_shots` | labplus_shots_show |
| `labplus_walls` | labplus_walls_show |
| `labplus_inspector` | labplus_inspector_show |
| `labplus_disabled` | labplus_disabled_volumes_show |
| `labplus_history` | labplus_volume_history_show |
| `labplus_fill` | labplus_viewer_fill |
| `labplus_distance` | labplus_viewer_distance |
| `labplus_trigger` | labplus_trigger_set |
| `labplus_path` | labplus_path_show |
| `labplus_player` | labplus_player_show |
| `labplus_attempts` | labplus_attempts_show |
| `labplus_surface` | labplus_surface_show |
| `labplus_clear` | labplus_recording_clear |
| `labplus_mark` | labplus_markers_add |
| `labplus_enemies` | labplus_enemies_show |
| `labplus_enemy_hp_bars` | labplus_enemy_hp_bars_show |
| `labplus_position` | labplus_position_show |
| `labplus_angles` | labplus_angles_show |
| `labplus_timers` | labplus_timers_show |
| `labplus_techs` | labplus_techs_show |

## Game cheat commands

Commands such as `noclip`, `notarget` and `god` are **game commands**, not LAB Plus-specific commands. They are made available through the relevant cheat / Meathook setup in DESRU, and behave as toggles.

If a command is unavailable, make sure the game was started through LAB Plus and the required **Meathook** integration is enabled in DESRU.
