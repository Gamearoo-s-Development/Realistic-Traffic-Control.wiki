# OpenComputers Traffic Light Card

With **OpenComputers** installed, craft a **Traffic Light Card**, pair lights to it, put the card in a computer, and script the intersection.

The component name is `traffic_light_card`.

ComputerCraft uses the **control box** as a peripheral instead. That is a different setup: [ComputerCraft-Docs](ComputerCraft-Docs).

## Card tiers (how many lights)

Default limits (changeable in config):

| Tier | Max lights |
|------|------------|
| 1 | 20 |
| 2 | 144 |
| 3 | 384 |
| Creative | huge (max int) |

Config keys: `trafficLightCardT1Capacity`, `trafficLightCardT2Capacity`, `trafficLightCardT3Capacity`.

## Pairing by hand

Hold the card and **right-click**:

- A **traffic light** → add or remove that light
- A **traffic sensor** → add or remove (up to **20** by right-click)

From a script, `pairSensor` allows up to **8** sensors.

**Pedestrian buttons** are only paired from a script with `pairPedButton` (also up to 8). Right-click does not pair ped buttons to the card.

## Using the card in a computer

1. Pair your lights (and sensors if you need them).
2. Put the card in the computer.
3. In Lua:

```lua
local component = require("component")
local card = component.traffic_light_card
```

You can also address the card by its OpenComputers UUID.

## Methods (per light)

| Method | What it does | Uses power? |
|--------|----------------|-------------|
| `listBlockIDs()` | List of paired light IDs | No |
| `listBlockPos()` | List of `{x,y,z}` positions | No |
| `states` | Table of valid bulb names (property, not a call) | No |
| `setState(...)` | Turn a bulb on/off/flash on one light (by x,y,z **or** id) | Yes |
| `clearStates(...)` | Clear one light | Yes |
| `getStates(...)` | Read bulb states for one light | Yes |
| `pairSensor(...)` | Pair/unpair a sensor (max 8 from script) | No |
| `listSensors()` | Paired sensor positions | No |
| `isSensorTripped(...)` | Is the sensor volume occupied? Optional width/height/length | No |
| `pairPedButton(...)` | Pair/unpair a ped button (max 8) | No |
| `listPedButtons()` | Paired ped button positions | No |
| `pressPedButton(...)` | Fake a button press | Yes |
| `changeBulb(...)` | Swap one bulb type for another on a light | Yes |

`setState` / `clearStates` / `getStates` accept either `x, y, z` or a single light id from `listBlockIDs()`.

## Controlling a whole approach at once

Lights know their approach (**north / south / east / west**) from Facing on the [frame](Traffic-Light-Frames) (or Auto from rotation).

Use these when you want every northbound head to change together:

| Method | What it does | Uses power? |
|--------|----------------|-------------|
| `listDirections()` | Which approaches have paired lights | No |
| `listPairedLights()` | Each light with x, y, z, id, and direction | No |
| `listBlockPosByDirection(direction)` | Positions for one approach | No |
| `setStateForDirection(direction, state, active, flash)` | Set a bulb on all lights for that approach (skips lights missing that bulb) | Yes |
| `clearStatesForDirection(direction)` | Power off all lights on that approach | Yes |
| `getStatesForDirection(direction)` | States for each light id on that approach | Yes |
| `changeBulbForDirection(direction, oldBulb, newBulb)` | Swap a bulb type on that approach | No |

Direction names: `north`, `south`, `east`, `west` (or short `n`, `s`, `e`, `w`). Case does not matter.

## Digital signs and message boards

The same card can also talk to **digital sign controllers** and **message boards** (link signs, set text, modes like arrows/caution, brightness, schedule, and so on). Method names start with things like `linkDigitalSign`, `setDigitalSign…`, `setMessageBoard…`. Check `card` methods in-game or the script builder at https://oc.gamearoo.dev/ for the full list.

Message board modes include: `TEXT`, `ARROW_LEFT`, `ARROW_RIGHT`, `ARROW_BOTH`, `CAUTION`, `OFF`.

## Power

Some calls spend OpenComputers energy. Cost scales with distance² from the computer to the light:

`draw = trafficLightCardDrawPerBlock × distance²`

Default `trafficLightCardDrawPerBlock` is `0.01`.

## Examples

Copy-paste scripts: [OC-Examples](OC-Examples)

More patterns: [Automation-Cookbook](Automation-Cookbook)
