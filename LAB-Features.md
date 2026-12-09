# LAB Features

The **LAB** tab includes the same core functions as the standalone [LAB utility](https://github.com/IlyaTsyganov/LAB). In LAB Plus they appear alongside the Viewer, Research and Saves features, so you don't need to run both apps just to use those controls.

Everything on this tab can be adjusted while DOOM Eternal is running, as long as the game was started through LAB Plus.

## Speedometers

![Speedometer visibility, position, size and text colors](images/05-lab-speedometers.png)

*The **Enabled switch (1)** controls speedometer display. Configure **Horizontal (2)**, **Landing (3)** and **Vertical (4)** separately, including visibility, position, size and color. The Vertical row also contains **Show +/− sign**.*

The speedometers display movement speed in-game, making them useful for jumps, landings and route practice.

| Meter | What it shows |
| --- | --- |
| **Horizontal** | Your current horizontal movement speed. |
| **Landing** | Your horizontal speed when you land. |
| **Vertical** | How quickly you're moving up or down. |

### Show speedometers

1. Go to **LAB → Speedometers**.
2. Turn on the main **Enabled** switch.
3. Choose which individual meters are visible.
4. Return to the game to see the readouts.

The main switch controls speedometer display as a whole. Individual visibility choices are remembered when you turn the main switch off.

### Customize each meter

Every meter has independent settings:

- **Visible:** Show or hide it without affecting the others.
- **X / Y:** Move the text to a different position on-screen.
- **Size:** Increase or decrease the readout.
- **Color:** Choose a text color that stands out in your gameplay.

The vertical meter also has **Show +/− sign**. With it enabled, a plus sign means upward movement and a minus sign means downward movement. Disable it if you prefer the unsigned speed value.

For speedometer commands, see [Console Commands](Console-Commands#lab-speedometer-commands).

## Game options

![Game options with the checkpoint and mission reset delay control](images/06-lab-options.png)

*Game options include **Lighting Fix (1)**, **Q/E + Modbot fix (2)**, **Remove checkpoint and mission reset delay (3)**, **Hide AMD driver line (4)** and **Red screen opacity (5)**.*

## Lighting Fix

**Lighting Fix** corrects certain lighting issues where the correction is applicable. Its switch is part of the same LAB feature set as the standalone LAB app.

Keep the game running through LAB Plus, then turn the option on or off as needed. If the UI reports that the fix isn't applicable to the current setup, the game's original lighting behavior is retained.

## Q/E + Modbot fix

This helps prevent a specific input problem: holding a key bound to **Q** or **E** when opening the Modbot can unintentionally move between weapon tabs.

Turn on **Q/E + Modbot fix** to protect against that accidental repeated input. It does not remap your keys or add a separate FPS limiter.

## Remove checkpoint and mission reset delay

Enable **LAB → Game options → Remove checkpoint and mission reset delay** to bypass the pause-menu timers for **Load Checkpoint** and **Reset Mission**. The option applies to supported DOOM Eternal patches from 2.0 onward. Patches 1.0 and 1.1 already allow these actions without the timers.

## Hide AMD driver line

This removes driver and hardware-name lines from the game's performance statistics. Despite the option's name, the hardware-name hiding also applies to CPU and GPU names from other manufacturers.

This doesn't remove unrelated gameplay information.

## Red screen opacity

Use the slider to change the intensity of the red low-health screen effect:

- **100%:** Original DOOM Eternal effect.
- **50%:** Half the usual opacity.
- **0%:** Red low-health screen effect removed.

This is a visual setting. It doesn't change your health, damage or protection.

## LAB indicator

The in-game LAB Plus indicator may show **M**, **R**, or **MR**, depending on your selected settings. **M** represents the Q/E + Modbot fix and **R** indicates that red-screen opacity has been changed from its default value.

The indicators are informational; you don't need to configure them separately.

## Do I need Meathook for the LAB tab?

The LAB speedometers and basic game-options controls are independent of the Meathook-based research tools. For other features such as advanced in-game inspection, check [Research Tools](Research-Tools) and the [Meathook setup guide](Installation-and-first-launch#using-meathook-with-desru).
