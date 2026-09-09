# Integrations

Realistic Traffic Control works on its own. Extra mods unlock optional features. You do **not** need any of these to build roads, signs, traffic lights, or crossings.

## Quick list

| Mod | Required? | What you get |
|-----|-----------|--------------|
| *(none)* | — | Full traffic lights, signs, crossings, sensors, control box |
| **OpenComputers** | Optional | Traffic Light Card — script lights, sensors, signs, message boards |
| **ComputerCraft** | Optional | Control box becomes a `traffic_light_card` peripheral |
| **Immersive Railroading** | Optional | Trains are seen by crossing relays and shunts (mod **4.1.3+**) |
| **Create** | Optional (**1.21.1**) | Trains, recipes, movable traffic lights on contraptions, sensors + Aeronautics — full guide: [Create-Integration](Create-Integration) |
| Vehicle mods (Immersive Vehicles, etc.) | Optional | Cars trip traffic sensors if listed in config |

Minecraft versions and loaders: see [Version-Info](Version-Info).

| Minecraft | Loader | Status |
|-----------|--------|--------|
| **1.12.2** | Forge 14.23.5.x | Stable |
| **1.21.1** | NeoForge 21.1.x | **Alpha** |

**1.21.1 is Alpha.** Major features are available; Alpha is mainly testing and polish. Computer and train integrations may still change. Current RTC versions: **1.12.2 → 4.1.2**, **1.21.1 → 4.1.3**. See [Version-Info](Version-Info).

---

## OpenComputers

**Install both** Realistic Traffic Control and OpenComputers.

### What unlocks

- Craftable **Traffic Light Card** (several tiers)
- Pair lights by right-clicking with the card
- Put the card in a computer and use the `traffic_light_card` component
- Control lights one-by-one or by whole direction (`north`, `south`, …)
- Link / drive digital signs and message boards from scripts

### How to start

1. Craft a Traffic Light Card.
2. Right-click traffic lights to pair them to the card.
3. Insert the card into an OpenComputers computer.
4. In Lua: `component.traffic_light_card`

Full guide: [OpenComputers-and-Traffic-Lights](OpenComputers-and-Traffic-Lights)  
Scripts: [OC-Examples](OC-Examples)  
Script helper site: https://oc.gamearoo.dev/

### Notes

- Some card methods use OC energy (farther lights cost more).
- Ped buttons on the card are paired from script (`pairPedButton`), not by right-click.
- Without OpenComputers, the card items simply won’t appear / won’t work as OC components.

---

## ComputerCraft

**Install both** Realistic Traffic Control and ComputerCraft (or a compatible CC fork for 1.12.2).

### What unlocks

- Every **Traffic Light Control Box** can be wrapped as a peripheral named `traffic_light_card`
- Scripts can list paired lights, set bulbs, queue pedestrian phases, list ped buttons

This is **not** the OpenComputers card. You do not put an OC card in the box. The box itself is the peripheral.

### How to start

1. Pair lights (and sensors / buttons if you want) to the control box with the **Tuner**.
2. Place a computer next to the box, or connect with a wired modem.
3. Wrap the side: `peripheral.wrap("left")` (use the correct side).

Full guide: [ComputerCraft-Docs](ComputerCraft-Docs)  
Scripts: [CC-Examples](CC-Examples)

### OC vs ComputerCraft (short)

| | OpenComputers | ComputerCraft |
|--|---------------|---------------|
| Hardware | Traffic Light **Card** in a computer | **Control box** as peripheral |
| Pair lights to | The card | The control box (Tuner) |
| Control by whole direction | Yes | No (one light at a time) |

You can run both mods together; they don’t replace each other.

---

## Immersive Railroading

**Install both** Realistic Traffic Control and Immersive Railroading.

### What unlocks (4.1.3+)

Crossing **relays** and **shunts** can detect IR trains along the track corridor (same kind of scan used for other train mods where supported).

### How to use

1. Build your crossing (gates, lamps, bells, relay, shunts) as usual.
2. Pair devices to the relay with the **Tuner**.
3. With IR installed, trains on the line can activate the crossing without extra redstone for detection.

Without Immersive Railroading, crossings still work with other detection methods the mod already supports (shunts, redstone, and so on).

---

## Create (1.21.1)

Create support (trains, recipes, movable traffic lights on contraptions, sensors + Create Aeronautics, Ponders coming soon) has its own page:

**[Create Integration](Create-Integration)**

---

## Vehicle mods and traffic sensors

Traffic sensors look for entity types listed in config:

`traffic_lights.sensorClasses` in `config/realistictrafficcontrol.cfg`

Defaults already include several popular vehicle mods. If a car never trips a sensor:

1. Pair the sensor to the control box with the Tuner (for Automatic Mode).
2. Add that vehicle’s entity class name to `sensorClasses`.
3. Reload config (`/realistictrafficcontrol configreload`) or restart.

Details: [Sensors-Guide](Sensors-Guide)

---

## Sign pack tools (not Minecraft mods)

These are websites / apps, not Forge mods:

| Tool | Link |
|------|------|
| Signpack maker (web) | https://signs.gamearoo.dev |
| Signpack maker (Windows app) | https://signs.gamearoo.dev/app/ |
| OpenComputers script builder | https://oc.gamearoo.dev/ |

Custom packs go in `tc_signpacks/`. See [Making-a-Custom-Sign-Pack](Making-a-Custom-Sign-Pack).

---

## Install tip

On a dedicated server, install Realistic Traffic Control **and** any integrations you use on **both** the server and every client. Clients missing OpenComputers/ComputerCraft/IR just won’t get those features; missing RTC itself will cause sync problems.

For **1.21.1**, use the **NeoForge** jar and matching NeoForge for 1.21.1. That build is **alpha** — fine for testing, risky as the only build on a busy survival server.

## Related pages

- [Version-Info](Version-Info)
- [Compatibility](Compatibility)
- [Installation-and-Setup](Installation-and-Setup)
- [Create-Integration](Create-Integration)
- [OpenComputers-and-Traffic-Lights](OpenComputers-and-Traffic-Lights)
- [ComputerCraft-Docs](ComputerCraft-Docs)
