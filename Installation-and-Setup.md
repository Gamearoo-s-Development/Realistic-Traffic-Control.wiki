# Installation and Setup

Realistic Traffic Control runs on two Minecraft versions. **Use the matching jar.**

| Minecraft | Loader | Status | Current RTC version |
|-----------|--------|--------|---------------------|
| **1.12.2** | Forge **14.23.5.x** | **Stable** — bug fixes only | **4.1.2** |
| **1.21.1** | NeoForge **21.1.x** | **Beta** — new features here | **4.2.0** |

Version details: [Version-Info](Version-Info)  
Optional mods: [Integrations](Integrations)

**1.21.1 is Beta.** Prefer it if you want the newest features (pole mounting, Create Ponders, Power Grid, and so on). **1.12.2** remains fine for older packs; it no longer gets new features—only bug fixes.

Updates are not guaranteed for both Minecraft versions at once. **4.2.0** is **1.21.1-only**. Different version numbers on different Minecraft versions is normal.

## What you need

### Minecraft 1.12.2 (maintenance)

- Minecraft **1.12.2**
- Forge **14.23.5.x**
- RTC **4.1.2** (1.12.2 jar)

### Minecraft 1.21.1 (Beta — recommended for new builds)

- Minecraft **1.21.1**
- NeoForge **21.1.x**
- RTC **4.2.0** (1.21.1 jar)

If CurseForge still shows an older 1.21.1 build while review finishes, get **4.2.0** from [Modrinth](https://modrinth.com/mod/realistic-traffic-control).

### Optional mods

See [Integrations](Integrations). On **1.21.1** also see [Create-Integration](Create-Integration) and Power Grid notes there / on Integrations.

## Install

1. Install the correct loader (Forge for 1.12.2, NeoForge for 1.21.1).
2. Drop the matching RTC `.jar` into `mods/`.
3. Launch once so config and folders are created.

Do **not** mix jars across Minecraft versions.

## Files the mod creates

In your instance folder (next to `mods`):

- `config/realistictrafficcontrol.cfg` — settings  
- `tc_signpacks/` — custom sign pack zip files  

## First intersection (quick start)

1. **Build your lights** — frame, bulbs, Facing if needed, then place. On **1.21.1**, you can click frames/signs onto pole faces to mount them.  
   [Traffic-Light-Frames](Traffic-Light-Frames)

2. **Place a Traffic Light Control Box**.

3. **Link with the Tuner** — select the box, then click lights / sensors / ped buttons.

4. **Open the control box** — Manual without sensors/buttons; Automatic when sensors or ped buttons are paired.  
   [Traffic-Light-Control-Box](Traffic-Light-Control-Box)

5. **Optional automation** — [OpenComputers-and-Traffic-Lights](OpenComputers-and-Traffic-Lights), [ComputerCraft-Docs](ComputerCraft-Docs), [Integrations](Integrations)

## Dedicated servers

- Same Minecraft version and loader on server and every client.
- Matching RTC jar for that Minecraft version.
- Same optional integrations if you use them.

## Downloads

- [CurseForge](https://www.curseforge.com/minecraft/mc-mods/realistic-traffic-control)
- [Modrinth](https://modrinth.com/mod/realistic-traffic-control)
- Discord: https://discord.gamearoo.dev/

## More help

- [Version-Info](Version-Info)
- [Integrations](Integrations)
- [Create-Integration](Create-Integration)
- [Blocks-and-Items](Blocks-and-Items)
- [Sensors-Guide](Sensors-Guide)
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)
