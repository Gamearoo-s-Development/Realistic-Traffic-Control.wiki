# Traffic Light Frames

Traffic light **frames** are craftable items used to build placeable traffic light blocks. Load bulbs into a frame, configure options in its GUI, then place the frame in the world to create a finished signal head.

Bulb item: `traffic_light_bulb` (metadata selects bulb type).

## Opening the frame GUI

- **Right-click** while holding a frame in your hand.

The GUI shows the frame layout for that variant. Each lit position has one or two bulb slots.

## Bulb slots

Each bulb position on the frame has:

- **Primary slot** — main bulb for that position.
- **Secondary slot** — optional second bulb for the same position (offset to the right in the GUI).

When the light is placed, both bulbs are saved on the block. The controller and automation APIs treat either bulb as valid for that slot when setting states.

Empty slots are allowed; unfilled positions simply have no bulb installed.

## Allow Flash

Each filled bulb position has an **Allow Flash** checkbox (shown next to the slot when a bulb is installed).

- **Checked** (default): that position may flash when the controller or automation requests it.
- **Unchecked**: flash requests for bulbs in that position are ignored.

This is useful when a physical lens should only ever be steady on or off.

## Approach facing

At the top of the frame GUI, use the **Facing** buttons to set which approach direction the signal serves:

| Button | Meaning |
|--------|---------|
| **Auto** | Derive direction from block rotation when placed (default). |
| **N / S / E / W** | Force a specific approach direction. |

Approach facing affects:

- How the **Traffic Light Control Box** groups and serves the light.
- OpenComputers direction APIs (`listDirections()`, `setStateForDirection(...)`, etc.).
- Whether the light is paired as **N/S** or **W/E** when using the **Crossing Relay Tuner** on a control box.

The current setting is shown on the frame item tooltip (`Approach: Auto (from rotation)` or `Approach: North`, etc.).

### Changing approach on a placed light

**Sneak + use** a traffic light block with the **screwdriver** to cycle approach facing:

`Auto` → `North` → `South` → `East` → `West` → `Auto`

Normal screwdriver use (without sneaking) still rotates the block as before.

## Placing a frame

- **Use** the frame on a block (same as placing any block).
- The traffic light is placed facing based on your view angle.
- Bulb layout, **Allow Flash** settings, and **approach facing** are copied to the placed block.
- The frame item is consumed.

## Frame variants

| Item | Type label | Bulb positions |
|------|------------|----------------|
| `traffic_light_1_frame` | Standard | 1 |
| `traffic_light_2_frame` | Standard | 2 |
| `traffic_light_4_frame` | Standard | 4 |
| `traffic_light_5_frame` | Standard | 5 |
| `traffic_light_frame` | Standard | 3 |
| `traffic_light_2_hoz_frame` | Horizontal | 2 |
| `traffic_light_4_hoz_frame` | Horizontal | 4 |
| `traffic_light_5_hoz_frame` | Horizontal | 5 |
| `traffic_light_hoz_frame` | Horizontal | 3 |
| `traffic_light_6_frame` | T | 4 |
| `traffic_light_7_frame` | HAWK Beacon | 3 |
| `traffic_light_8_frame` | Upside-down T | 4 |
| `traffic_light_doghouse_frame` | Doghouse | 5 |

Each frame places its matching traffic light block (for example, `traffic_light_5_frame` → `traffic_light_5`).

## Related pages

- Control box behavior: [Traffic-Light-Control-Box](Traffic-Light-Control-Box)
- Block/item quick reference: [Blocks-and-Items](Blocks-and-Items)
- OpenComputers direction APIs: [OpenComputers-and-Traffic-Lights](OpenComputers-and-Traffic-Lights)
