# Installation and Setup

Realistic Traffic Control runs on two Minecraft versions. **Use the matching jar.**

| Minecraft | Loader | Status | Current RTC version |
|-----------|--------|--------|---------------------|
| **1.12.2** | Forge **14.23.5.x** | **Stable** (recommended) | **4.1.2** |
| **1.21.1** | NeoForge **21.1.x** | **Alpha** | **4.1.3** |

Version details and release policy: [Version-Info](Version-Info)  
Optional mods: [Integrations](Integrations)

**1.21.1 is Alpha.** Big features are already there; Alpha means more testing and polish. Prefer **1.12.2 (4.1.2)** for a reliable everyday setup.

Starting with **4.1.3**, updates are not guaranteed for both Minecraft versions at once. **4.1.3** was **1.21.1-only**. Your 1.12.2 and 1.21.1 jars may show different version numbers—that’s normal.

## What you need

### Stable — Minecraft 1.12.2

- Minecraft **1.12.2**
- Forge **14.23.5.x**
- RTC **4.1.2** (1.12.2 jar)

### Alpha — Minecraft 1.21.1

- Minecraft **1.21.1**
- NeoForge **21.1.x**
- RTC **4.1.3** (1.21.1 jar, alpha)

### Optional on either Minecraft version

See [Integrations](Integrations):

- **OpenComputers** — Traffic Light Card  
- **ComputerCraft** — control box peripheral  
- **Immersive Railroading** — train detection for crossings where supported  
- **Create** — on **1.21.1**: see [Create-Integration](Create-Integration)  

## Install

1. Install the correct loader (Forge for 1.12.2, NeoForge for 1.21.1).
2. Drop the matching RTC `.jar` into `mods/`.
3. Launch once so config and folders are created.

Do **not** put a 1.12.2 jar in a 1.21.1 instance (or the other way around).

## Files the mod creates

In your instance folder (next to `mods`):

- `config/realistictrafficcontrol.cfg` — settings  
- `tc_signpacks/` — custom sign pack zip files  

## First intersection (quick start)

1. **Build your lights** — frame, bulbs, Facing if needed, then place.  
   [Traffic-Light-Frames](Traffic-Light-Frames)

2. **Place a Traffic Light Control Box**.

3. **Link with the Tuner** — select the box, then click lights / sensors / ped buttons.

4. **Open the control box** — Manual without sensors/buttons; Automatic when sensors or ped buttons are paired.  
   [Traffic-Light-Control-Box](Traffic-Light-Control-Box)

5. **Optional automation** — [OpenComputers-and-Traffic-Lights](OpenComputers-and-Traffic-Lights), [ComputerCraft-Docs](ComputerCraft-Docs), [Integrations](Integrations)

On **1.21.1 alpha**, if something doesn’t match this guide, trust the game—the port is still being polished.

## Dedicated servers

- Same Minecraft version and loader on server and every client.
- Matching RTC jar for that Minecraft version.
- Same optional integrations if you use them.
- Prefer **1.12.2** for large public servers until **1.21.1** leaves Alpha.

## More help

- [Version-Info](Version-Info)
- [Integrations](Integrations)
- [Blocks-and-Items](Blocks-and-Items)
- [Sensors-Guide](Sensors-Guide)
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)
