# Traffic Light Frames

Frames are how you build traffic lights in Realistic Traffic Control.

1. Craft a frame.
2. Put bulbs in it.
3. Set facing (optional).
4. Place the frame in the world.

You need **Traffic Light Bulbs** for the lenses. Different bulb types (red, yellow, green, arrows, walk/don’t walk, and so on) are different variants of the same bulb item.

## How to open the frame menu

Hold a frame in your hand and **right-click**.

You’ll see the layout for that frame type, with a slot for each light position.

## Putting bulbs in

Each light position has:

- A **main bulb slot**
- A **second bulb slot** next to it (optional)

Use the second slot if you want two different lenses in the same spot (for example a green ball and a green arrow that share a housing). You can leave slots empty if that position doesn’t need a bulb.

## Flash checkbox

When a bulb is installed, a **Flash** checkbox appears next to that position.

- Checked (default): that lens is allowed to flash when the control box or a computer asks it to.
- Unchecked: that lens stays steady. Flash requests are ignored for that position.

Useful if a real-world lens would never flash.

## Facing (which way the light “serves”)

At the top of the frame menu you’ll see **Facing:** with buttons:

| Button | What it means |
|--------|----------------|
| **Auto** | Figure it out from which way the block is rotated when you place it (default). |
| **N / S / E / W** | Force north, south, east, or west. |

This is the **approach** the signal is for — the direction traffic is coming from when looking at that light.

It matters for:

- How the **Traffic Light Control Box** groups lights
- Which side (N/S or W/E) the light pairs to when you use the **Tuner**
- OpenComputers scripts that control lights by direction (`north`, `south`, and so on)

Hover the frame item to see the current setting, like `Approach: Auto (from rotation)` or `Approach: North`.

### Already placed a light? Change facing with the screwdriver

1. Hold a **Screwdriver**.
2. **Sneak** and right-click the traffic light.
3. Facing cycles: Auto → North → South → East → West → Auto.

Without sneaking, the screwdriver still **rotates** the block like usual.

## How to place the light

### Normal placement

Right-click a block face with the finished frame (same as placing any block).

- The light faces based on the direction you’re looking (unless you set Facing in the menu).
- Bulbs, Flash settings, and Facing all carry over.
- The frame is used up.

### Mount to a pole face (1.21.1 / 4.2.0+)

On **Minecraft 1.21.1**, you can click a finished **frame** or a **sign** onto the **side of a compatible pole**. It attaches to that face automatically—much easier for rotated poles and angled setups.

- The piece sits on the clicked face and follows the pole’s angle.
- Turning the pole with a **screwdriver** can turn the mounted pieces together as one assembly.
- Create Ponders (with Create installed) also demonstrate mounting — see [Create-Integration](Create-Integration).

**Note:** **Horizontal poles** do **not** currently support angled placement the same way. Angle support for horizontal poles may come later.

This mounting behavior is a **1.21.1** feature. The **1.12.2** build does not get new placement features going forward.

## Frame types

| Frame | Style | How many lens positions |
|-------|--------|-------------------------|
| 1-light frame | Standard | 1 |
| 2-light frame | Standard | 2 |
| 3-light frame | Standard | 3 |
| 4-light frame | Standard | 4 |
| 5-light frame | Standard | 5 |
| 2-light horizontal | Horizontal | 2 |
| 3-light horizontal | Horizontal | 3 |
| 4-light horizontal | Horizontal | 4 |
| 5-light horizontal | Horizontal | 5 |
| T-shaped frame | T | 4 |
| Upside-down T frame | Upside-down T | 4 |
| HAWK beacon frame | HAWK Beacon | 3 |
| Doghouse frame | Doghouse | 5 |

Pick the frame that matches the signal head you want. Each one places its matching traffic light block.

## Next steps

- Pair lights to a control box: [Installation-and-Setup](Installation-and-Setup)
- Control box options: [Traffic-Light-Control-Box](Traffic-Light-Control-Box)
- Item list: [Blocks-and-Items](Blocks-and-Items)
