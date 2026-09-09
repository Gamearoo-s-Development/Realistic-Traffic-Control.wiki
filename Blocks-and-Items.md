# Blocks and Items

Quick list of what things are and where to read more.

## Traffic lights

Placeable signal heads (built from frames + bulbs):

- Standard and horizontal: 1, 2, 3, 4, 5 light, plus doghouse
- Special shapes: T, upside-down T, HAWK beacon

How to build them: [Traffic-Light-Frames](Traffic-Light-Frames)

## Control and detection

**Traffic Light Control Box**  
Runs the intersection. Right-click for the menu.  
Guide: [Traffic-Light-Control-Box](Traffic-Light-Control-Box)

With ComputerCraft installed, the box also acts as a `traffic_light_card` peripheral.  
See [ComputerCraft-Docs](ComputerCraft-Docs).

**Traffic sensors** (left / straight / right)  
Detect vehicles (and other entities you list in config). Pair them to a control box with the Tuner for Automatic Mode.  
See [Sensors-Guide](Sensors-Guide) and [Configuration](Configuration).

**Redstone sensor**  
Puts out redstone strength 15 when something is in its scan area. Simple redstone hookup.

**Pedestrian button**  
Press to request a walk phase on paired control boxes.

## Signs and boards

**Sign / Street sign**  
Normal road signs (including custom sign packs). On **1.21.1 (4.2.0+)**, click a sign onto a compatible pole face to mount it—see [Traffic-Light-Frames](Traffic-Light-Frames).

**Digital sign**  
Electronic display sign. Often driven by a Digital Sign Controller or OpenComputers.

**Digital Sign Controller**  
Links to digital signs and sets what they show.

**Message board**  
Larger board with text, arrows, caution, schedules/pages, and linking built into the block.

## Poles and street furniture

Poles (metal, wood, plus, T, D, DH, C, H, CH, U-T, horizontal), wire anchors, cones, channelizers, drums, Type 3 barriers, concrete barriers, street lights, light sources.

On **1.21.1 (4.2.0+)**, frames and signs can auto-mount to pole faces. Horizontal poles do not support angled placement yet. Details: [Traffic-Light-Frames](Traffic-Light-Frames).

## Railroad crossing

Crossing gate bases and related crossing equipment (gates, lamps, bells, overheads, shunts, wig-wags, and so on). Pair crossing gear to a relay with the Tuner where the mod expects it.

## Tools

**Screwdriver**  
- Click RTC blocks to rotate them.  
- Sneak-click to rotate the other way.  
- On a **traffic light**, sneak-click cycles **approach facing** (Auto → N → S → E → W).  
See [Traffic-Light-Frames](Traffic-Light-Frames).

**Wire cutter / Cover hook**  
Used with poles, wires, and covers as labeled in-game.

**Tuner (Crossing Relay Tuner)**  
Select a control box or relay, then click lights, sensors, buttons, or crossing devices to pair or unpair them.

## Building parts

**Traffic Light Bulb** — lenses for frames.  
**Frames** — see [Traffic-Light-Frames](Traffic-Light-Frames) for every type and the frame menu.

## Computers

**Traffic Light Card** (OpenComputers)  
Tiered cards you fill with paired lights (and sensors/buttons via the card). Put the card in a computer to script the intersection.  
See [OpenComputers-and-Traffic-Lights](OpenComputers-and-Traffic-Lights).

## Next steps

- [Installation-and-Setup](Installation-and-Setup)
- [Sensors-Guide](Sensors-Guide)
- [Server-Admin-Guide](Server-Admin-Guide)
