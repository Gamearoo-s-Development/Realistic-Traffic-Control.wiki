# Create Integration (1.21.1)

Realistic Traffic Control works with **Create** on **Minecraft 1.21.1 (NeoForge)**.

You need:

- RTC **1.21.1** jar (currently **4.2.0 Beta**)
- **Create** installed

Create is optional. Without it, RTC still runs—you just won’t get the Create-specific features below.

**1.21.1 is Beta.** Overview of all optional mods: [Integrations](Integrations). Version details: [Version-Info](Version-Info).

---

## What you get

| Feature | What it does |
|---------|----------------|
| **Create train detection** | Crossing relays / shunts can detect Create trains on Create track |
| **Sensors + contraptions** | Traffic sensors trip when Create contraptions pass through (including **Create Aeronautics** craft) |
| **Movable RTC blocks** | RTC works **on** moving contraptions — yes, that means **movable traffic lights** |
| **Create recipes** | Extra ways to craft several RTC items on Create machines |
| **Create Ponders** | In-game animated how-tos in Create’s ponder UI (**added in 4.2.0**) |

---

## Create train detection

Crossing equipment can see **Create trains** the same way other train detection works.

### How to set it up

1. Build Create track and your crossing (gates, lamps, bells, relay, shunts).
2. Pair devices to the relay with the **Tuner**.
3. Create trains on that corridor can activate the crossing when detection is set up.

Related: [Blocks-and-Items](Blocks-and-Items), [Installation-and-Setup](Installation-and-Setup).

---

## Traffic sensors and contraptions

RTC traffic sensors treat **Create contraptions** as valid traffic. That includes:

- Normal Create moving assemblies
- Movable builds that use the same contraption system, such as **Create Aeronautics** vehicles and platforms

If a contraption moves through a paired sensor’s scan area, the sensor can trip and the **Traffic Light Control Box** can use that demand in Automatic Mode.

### How to try it

1. Place **traffic sensors** and pair them to a control box with the Tuner.
2. Drive a Create contraption (or Create Aeronautics craft) through the sensor area.
3. The box can react like any other sensor trip.

See [Sensors-Guide](Sensors-Guide) and [Traffic-Light-Control-Box](Traffic-Light-Control-Box).

---

## Movable traffic lights (RTC on contraptions)

RTC is not limited to “something drove past a sensor.”

Blocks can sit **on** a Create contraption and move with it. That means:

- **Movable traffic lights**
- Poles, signs, lamps, and other RTC gear you build into the assembly

Useful for Create Aeronautics craft, elevators, rotating stages, parade floats, and other moving builds.

### How to do it

1. Build your contraption as you normally would in Create.
2. Place RTC blocks as part of that assembly.
3. When the contraption moves, those lights and devices move with it.

---

## Create recipes

With Create installed, extra recipes unlock so you can make several RTC items on Create machines (alongside normal crafting where those recipes exist).

| Create recipe type | Examples of what you can make |
|--------------------|-------------------------------|
| **Compacting** | Traffic Light Control Box, Message Board |
| **Mixing** | Digital Sign |
| **Mechanical crafting** | Digital Sign Controller |
| **Filling** | Street lights (single / double) |
| **Deploying** | Pedestrian crossing lamps |
| **Cutting** | Poles (from iron sheet) |
| **Pressing** | Horizontal pole |
| **Item application** | Wire anchor |

Open **JEI / REI / EMI** with Create installed to see exact layouts and ingredients.

---

## Create Ponders

Starting with **RTC 4.2.0**, RTC includes in-game **Create Ponders**—short animated scenes that show supported blocks, features, and setup (for example pole mounting and screwdriver assembly turns).

More Ponders may be added over time.

### How to open them

Use Create’s normal ponder UI (hold the ponder key / open ponder for an RTC item that has scenes—same as other Create addons). Look for the **Traffic Control** ponder tag.

---

## Tips

- Use the **1.21.1** RTC jar with NeoForge — Create support is for that Minecraft version.
- Install Create on **server and clients** if you play multiplayer.
- Pair sensors / relays with the **Tuner** before expecting automatic detection.

## Related pages

- [Integrations](Integrations)
- [Version-Info](Version-Info)
- [Compatibility](Compatibility)
- [Installation-and-Setup](Installation-and-Setup)
- [Traffic-Light-Frames](Traffic-Light-Frames)
- [Sensors-Guide](Sensors-Guide)
- [Traffic-Light-Control-Box](Traffic-Light-Control-Box)
- [Blocks-and-Items](Blocks-and-Items)
