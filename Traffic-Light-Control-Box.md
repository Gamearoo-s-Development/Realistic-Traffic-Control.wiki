# Traffic Light Control Box (GUI Options)

The **Traffic Light Control Box** is the central controller for RTC traffic lights. Right-click the block to open its GUI.

This page documents every option shown in the control box GUI in **1.12.2**.

## Modes

The control box has two modes:

### Manual Mode

Manual Mode is used when the control box **does not** have any sensors or pedestrian buttons paired.

- The control box uses **redstone power** as its “state”:
  - **Powered** = apply the *Active* bulb selections
  - **Unpowered** = apply the *Inactive* bulb selections
- Use the **Direction** buttons (`N/S` and `W/E`) to choose which group of lights you are editing.

#### Bulb grid (Manual Mode)

Each bulb row can be configured for both redstone states:

- **Left column**: bulb is ON when the control box is **powered** (Active)
- **Right column**: bulb is ON when the control box is **unpowered** (Inactive)
- The small **F** checkbox next to each column toggles whether that bulb **flashes** in that state.

Tip: the bulb icons in the left side of the GUI represent groups of bulb types (example: the red icon covers solid red and straight-arrow red).

### Automatic Mode

Automatic Mode is used when the control box has **traffic sensors and/or pedestrian buttons paired**.

- The controller automatically alternates between **N/S** and **E/W** right-of-way.
- The **Direction** buttons (`N/S` and `W/E`) choose which set of timings you are editing.
  - Several timing fields are stored separately for **N/S** vs **E/W**.
- Click **Advanced** to open per-approach movement settings and system toggles (night flash, split direction, HAWK, etc.).

## Automatic Mode timing fields

All values are in **seconds**.

### Green Minimum

Label in GUI: `Green Minimum (0 = always use Max; otherwise used if no sensors trip)`

- If set to **0**, the controller always uses **Green Max** for the straight-green time.
- If set to **> 0**, this value is used as the straight-green time when **no sensors** are requesting service.

### Green Max

- Maximum straight-green duration for the selected axis (`N/S` or `W/E`).
- Used when sensor demand exists (or when Green Minimum is 0).

### Yellow Time

- How long the selected axis shows steady **yellow** when ending green.

### Red Time

- The **all-red clearance** duration used during the transition before the next movement runs.

### Left Arrow Min

Label in GUI: `Left Arrow Min (0 = always use Max; otherwise used if no sensors trip)`

- If set to **0**, the controller always uses **Left Arrow Max**.
- If set to **> 0**, this value is used when no left-demand is present.

### Left Arrow Max

- Maximum duration for protected/permitted left-turn handling on the selected axis.

### Cross Time

- Pedestrian **WALK** duration.
- Also used by the HAWK sequence when HAWK is enabled.

### Cross Warning Time

- Pedestrian **DON’T WALK / warning** duration.
- Also used by the HAWK sequence when HAWK is enabled.

### Right Arrow

- Duration used for right-turn arrow handling.
- Typically relevant when right-turn demand exists (for example, via right-turn sensors), and/or when split-direction logic is allowing a perpendicular right turn.

## Advanced Options

Open **Advanced** from Automatic Mode to configure per-approach movements and system-wide behavior.

### Per-approach movement settings

Select an approach (`N`, `S`, `E`, or `W`), then configure that approach independently.

#### Movement enabled (Straight / Left / Right)

Toggle whether each movement type is served for the selected approach.

- **ON**: the controller may run that movement during normal operation.
- **OFF**: that movement is disabled for the approach.

When a movement is **OFF**:

- Sensor demand for that movement is ignored.
- The controller applies the matching **Idle if OFF** state instead of cycling that movement.

Examples:

- **Right-only** approach: enable **Right** only, disable **Straight** and **Left**.
- **Straight + left only**: enable **Straight** and **Left**, disable **Right**.

#### Idle if OFF (Straight / Left / Right)

Controls what bulbs show when a movement is disabled.

- **Red**: hold that movement red (default).
- **Green**: hold that movement green even while disabled.

Use **Idle Green** for movements that should stay permissive while the controller is not actively serving them (for example, a free-flowing right turn).

#### FYA (Left / Right)

Per-turn flashing yellow arrow (FYA) behavior. Click to cycle modes:

| Mode | Label | Behavior |
|------|-------|----------|
| **Off** | `Off` | Protected turn only (no permissive flashing yellow arrow). |
| **On** | `On` | Permissive flashing-yellow arrows whenever controller logic allows. |
| **Night** | `Night` | Permissive FYA only during the night-flash window; steady red outside night. |

At daybreak, approaches using **Night** FYA run a short solid-yellow transition (based on **Yellow Time**) before holding red, instead of cutting abruptly from flash to red.

> **Note:** Older worlds that used the global **FYA Night Only** toggle are migrated to per-approach FYA settings automatically.

### System options

These toggles are in the **System Options** column of Advanced Options.

#### Night Flash

- When **ON**, the controller enters a night-flash state during the configured in-game night window.
- In night flash, one axis flashes **yellow** and the other flashes **red**.

In 1.12.2, the default night-flash window is:

- Start: `13000` (about **7 PM**)
- End: `0` (about **5 AM**)

#### Main Street: North

This selects which axis is treated as the “main street”.

- **ON**: North/South is main
- **OFF**: West/East is main

Effects:

- **Night Flash**: main street flashes yellow; cross street flashes red.
- **HAWK**: the HAWK sequence runs on the main street axis.

#### HAWK

- Enables the **HAWK beacon** style sequence (flashing yellow → solid yellow → solid red → flashing red) tied to pedestrian activity.
- Uses **Cross Time** and **Cross Warning Time** as the solid-red and flashing-red portions of the pedestrian stop.

#### Split Dir

- Enables **split-direction operation** within an axis.
- When enabled (and the axis is allowed), the controller can serve only **one approach direction at a time** (example: serve **northbound** separately from **southbound**) based on demand.

#### Split NS / Split EW

These only matter if **Split Dir** is ON.

- **Split NS**: allow split operation on the North/South axis
- **Split EW**: allow split operation on the West/East axis

If an axis split toggle is OFF, that axis behaves normally (both directions together) even if Split Dir is ON.

#### N / S / E / W

Per-approach enable toggles.

- **ON**: that approach is allowed to run normally
- **OFF**: that approach is treated as disabled and will be forced **red**

Notes:

- Sensor demand coming from disabled approaches is ignored.
- This is useful for **T-intersections** or intersections where one approach is not built.

## Approach facing (traffic lights)

The control box groups paired lights by **approach direction** (`north`, `south`, `east`, `west`).

Set approach facing when building a frame, or cycle it on placed lights with **sneak + screwdriver**. Full details: [Traffic-Light-Frames](Traffic-Light-Frames)

## Related pages

- Sensors and how they affect timing: [Sensors-Guide](Sensors-Guide)
- Pedestrian button pairing/behavior: [Blocks-and-Items](Blocks-and-Items)
- OpenComputers / ComputerCraft automation: [OpenComputers-and-Traffic-Lights](OpenComputers-and-Traffic-Lights), [ComputerCraft-Docs](ComputerCraft-Docs)
