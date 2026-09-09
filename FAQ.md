# FAQ

## Where is the config?

In your world/instance folder:

`config/realistictrafficcontrol.cfg`

Details: [Configuration](Configuration)

## What version is this wiki for?

| Minecraft | Status | Current RTC version |
|-----------|--------|---------------------|
| **1.12.2** + Forge | Stable | **4.1.2** |
| **1.21.1** + NeoForge | **Alpha** | **4.1.3** |

Version numbers can differ. **4.1.3** was **1.21.1-only**. Details: [Version-Info](Version-Info).

## Do I need OpenComputers or ComputerCraft?

No. They’re optional. Overview: [Integrations](Integrations).

## Should I use 1.21.1?

Only if you’re okay with an **Alpha** build. Features are largely there; polish and testing continue. Everyday or busy public servers should stick with **1.12.2 (4.1.2)** for now. Full 1.21.1 release is targeted for early 2027 (then RTC **5.0.0**).

## Why does my friend have 4.1.3 and I have 4.1.2?

They’re probably on different Minecraft versions. **1.12.2** is on **4.1.2**; **1.21.1** is on **4.1.3**. Updates don’t always ship for both Minecraft versions together.

## Where do custom sign packs go?

`tc_signpacks/` in the same instance folder.

See [Making-a-Custom-Sign-Pack](Making-a-Custom-Sign-Pack) and [Sign-Pack-Troubleshooting](Sign-Pack-Troubleshooting).

## How do I reload config without a full restart?

```
/realistictrafficcontrol configreload
```

See [Commands](Commands).

## How do I build a traffic light?

1. Craft a **frame**.
2. Right-click it to open the menu.
3. Put in **bulbs**, set **Flash** / **Facing** if you want.
4. Place the frame in the world.

Guide: [Traffic-Light-Frames](Traffic-Light-Frames)

## How do I connect lights to the control box?

Use the **Tuner**:

1. Right-click the control box.
2. Right-click each light (or sensor / ped button).

Click again to disconnect.  
Guide: [Installation-and-Setup](Installation-and-Setup)

## Why is my box stuck in Manual Mode?

Automatic Mode only starts when at least one **traffic sensor** or **pedestrian button** is paired. Pair one with the Tuner.

## Why is a light on the wrong side (N/S vs W/E)?

Check **Facing** on the frame, or sneak-click the placed light with a **screwdriver** to cycle approach facing.  
See [Traffic-Light-Frames](Traffic-Light-Frames).

## My OpenComputers card does nothing

- OpenComputers must be installed.
- Card must be in a card slot.
- Lights must be paired to the **card** (right-click lights while holding it).
- In the computer, check for `traffic_light_card` in `component.list()`.

See [OpenComputers-and-Traffic-Lights](OpenComputers-and-Traffic-Lights).

## My ComputerCraft computer can’t see the box

- ComputerCraft must be installed.
- Computer (or modem) must be on a side of the **control box**.
- Try `peripheral.getType("left")` (or the side you used). It should say `traffic_light_card`.

See [ComputerCraft-Docs](ComputerCraft-Docs).

## Sensors don’t see my cars

- Add that vehicle’s entity class to `traffic_lights.sensorClasses`.
- Try raising `traffic_lights.sensorScanHeight`.
- Make sure the sensor is paired to the control box if you expect Automatic Mode.

See [Sensors-Guide](Sensors-Guide).
