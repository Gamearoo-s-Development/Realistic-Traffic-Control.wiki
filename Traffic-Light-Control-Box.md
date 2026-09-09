# Traffic Light Control Box

The **Traffic Light Control Box** runs your intersection. Right-click it to open the menu.

## Manual vs Automatic

You don’t flip a “mode” switch. The box picks the mode based on what’s paired to it:

| Mode | When you get it |
|------|------------------|
| **Manual** | No traffic sensors and no pedestrian buttons paired |
| **Automatic** | At least one sensor and/or pedestrian button is paired |

### How to pair lights, sensors, and buttons

Use the **Tuner** (Crossing Relay Tuner):

1. Right-click the control box with the Tuner to select it.
2. Right-click a traffic light, sensor, or pedestrian button to link (or unlink) it.

Traffic lights are sorted onto the **N/S** or **W/E** side based on their **approach facing**. Set facing on the [frame](Traffic-Light-Frames), or sneak-click a placed light with the screwdriver.

---

## Manual Mode

Use redstone on the control box:

- **Powered** → “active” bulb settings
- **Unpowered** → “inactive” bulb settings

Use **N/S** and **W/E** to pick which group of lights you’re editing.

### Bulb grid

Each row is a bulb type (or a group that shares an icon).

- Left column: on when the box is powered
- Right column: on when the box is unpowered
- Small **F** next to a column: flash in that state

Tip: one icon can cover more than one related bulb (for example solid red and straight red arrow).

---

## Automatic Mode

The box cycles right-of-way between **N/S** and **W/E**.

- **N/S** / **W/E** buttons pick which timing set you’re editing (many times are stored separately per axis).
- **Advanced** opens per-direction movement settings and system toggles.

Times are in **seconds**.

### Timing fields

**Green Minimum**  
Label: `Green Minimum (0 = always use Max; otherwise used if no sensors trip)`

- `0` → always use Green Max for through green
- Above `0` → use this length when nothing is calling for green

**Green Max**  
Longest through-green for the selected axis when there is demand (or when Minimum is 0).

**Yellow Time**  
Steady yellow when ending green.

**Red Time**  
All-red clearance before the next movement.

**Left Arrow Min**  
Same idea as Green Minimum, but for left arrows (`0` = always use Left Arrow Max).

**Left Arrow Max**  
Longest left-turn phase for that axis.

**Cross Time**  
Pedestrian WALK time. Also used by HAWK when HAWK is on.

**Cross Warning Time**  
Pedestrian don’t-walk / warning time. Also used by HAWK.

**Right Arrow**  
How long right-turn arrows run when right demand (or split logic) calls for them.

---

## Advanced Options

From Automatic Mode, click **Advanced**.

### Pick a direction

Buttons **N**, **S**, **E**, **W** select which approach you’re editing. Settings below apply to that approach only.

### Enabled (Straight / Left / Right)

Turn each movement on or off for that approach.

- **ON** — the box can run that movement.
- **OFF** — that movement is skipped. Sensor calls for it are ignored, and **Idle if OFF** takes over for those bulbs.

Examples:

- Right-turn-only: Right **ON**, Straight and Left **OFF**
- Through + left only: Straight and Left **ON**, Right **OFF**

### Shared (Shared Turns)

When **ON** for that direction, left, U-turn, and right arrows run together with through green (for that approach only).

### No Opp R

Short for “no opposing right.” When **ON**, during this approach’s left phase the box holds back the **opposing** right turn.

### Idle if OFF

Only matters when that movement is **disabled**. (If the movement is ON, the button looks greyed and shows ON.)

Click to cycle what the disabled movement shows:

| Label | Meaning |
|-------|---------|
| **Arr Red / Arr Grn / Arr Yel** | Arrow red, green, or yellow |
| **Ball Red / Ball Yel / Ball Grn** | Solid (ball) red, yellow, or green |

Straight idle only cycles ball colors. Left/Right idle can use arrows or balls.

Example: keep a free right as **Arr Grn** while that movement stays disabled in the cycle.

### FYA (Left / Right)

Flashing yellow arrow for left and right, set separately. Click to cycle:

| Mode | What it does |
|------|----------------|
| **Off** | Protected turn only — no flashing yellow arrow |
| **On** | Flashing yellow arrow when the logic allows |
| **Night** | Flashing yellow only during Night Flash hours; red outside night |

If any approach uses **Night**, at sunrise the box does a short yellow step (based on Yellow Time) before locking red, so it doesn’t snap from flash to red.

Older worlds that had a single “FYA Night Only” switch are updated to these per-approach settings automatically.

### System Options

**Night Flash**  
During the night window, main street flashes yellow and the cross street flashes red.

Default window in 1.12.2:

- Start: about **7 PM** (time `13000`)
- End: about **5 AM** (time `0`)

**Main Street**  
Toggles between North/South main and West/East main.

- Night Flash: main street yellow, other street red
- HAWK: runs on the main street axis

**HAWK**  
Pedestrian HAWK sequence (flashing yellow → solid yellow → solid red → flashing red). Uses Cross Time and Cross Warning Time.

**Split Dir**  
Master switch for split approaches (serve one way of an axis at a time when demand calls for it).

**Split NS / Split EW**  
Only matter if Split Dir is on. Turn split on or off for that axis. If an axis split is off, both directions on that axis still run together.

**Power-On Flash**  
When on, the box stays in the startup red/yellow flashing state until you turn this off.

**N / S / E / W** (Approach column)  
Enable or disable a whole approach.

- **OFF** → that approach is forced red; its sensors are ignored  
- Handy for T-intersections or unfinished sides

---

## Approach facing

Lights are grouped by approach: north, south, east, west.

Set it when you build the [frame](Traffic-Light-Frames), or sneak-click a placed light with the screwdriver.

---

## Related pages

- Building lights: [Traffic-Light-Frames](Traffic-Light-Frames)
- Sensors: [Sensors-Guide](Sensors-Guide)
- ComputerCraft: [ComputerCraft-Docs](ComputerCraft-Docs)
- OpenComputers: [OpenComputers-and-Traffic-Lights](OpenComputers-and-Traffic-Lights)
