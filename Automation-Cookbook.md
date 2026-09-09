# Automation Cookbook

Short patterns and sample scripts for OpenComputers and ComputerCraft.

Full method lists:

- [OpenComputers-and-Traffic-Lights](OpenComputers-and-Traffic-Lights)
- [ComputerCraft-Docs](ComputerCraft-Docs)

## Ideas you can copy

### All-red before green

1. Clear (or set every light red).
2. Wait a couple of seconds.
3. Then give green.

Examples: [Examples](Examples)

### Flashing

Pass `true` for the flash flag when turning a bulb on.

- ComputerCraft: `setTrafficLightState(pos, bulb, on, flash)`
- OpenComputers: `setState(...)` or `setStateForDirection(...)`

### One whole direction (OpenComputers)

If several heads face the same way, don’t loop every light by hand:

- `listDirections()` — which approaches exist on the card
- `setStateForDirection(direction, state, active, flash)` — set them all
- `clearStatesForDirection(direction)` — clear that approach

Facing on the frame decides which direction a light counts as.

## Example: Two-way cycle (CC)

```lua
local card = peripheral.wrap("left")
local lights = card.listTrafficLights()

local function allRed(seconds)
  for _, pos in ipairs(lights) do
    card.clearTrafficLightState(pos)
    card.setTrafficLightState(pos, "Red", true, false)
  end
  sleep(seconds or 2)
end

while true do
  allRed(2)
  for _, pos in ipairs(lights) do
    card.clearTrafficLightState(pos)
    card.setTrafficLightState(pos, "Green", true, false)
  end
  sleep(10)

  allRed(2)
  for _, pos in ipairs(lights) do
    card.clearTrafficLightState(pos)
    card.setTrafficLightState(pos, "GreenArrowLeft", true, false)
  end
  sleep(5)
end
```

## Example: Pedestrian request (CC)

```lua
local card = peripheral.wrap("left")

-- queue a ped phase from automation
card.queueNorthSouthPed()
```

## Example: Four-way cycle by approach (OC)

```lua
local component = require("component")
local card = component.traffic_light_card

local function allRed(seconds)
  for _, dir in ipairs(card.listDirections()) do
    local ok, err = card.clearStatesForDirection(dir)
    if not ok then error(err) end
    ok, err = card.setStateForDirection(dir, "Red", true, false)
    if not ok then error(err) end
  end
  os.sleep(seconds or 2)
end

while true do
  for _, dir in ipairs(card.listDirections()) do
    allRed(2)
    local ok, err = card.setStateForDirection(dir, "Green", true, false)
    if not ok then error(err) end
    os.sleep(10)
  end
end
```

## Example: Sensor-driven hold (OC)

High-level idea:

- Use `listSensors()` + `isSensorTripped(...)` to decide whether to extend a green.
- Use `setState(...)` to apply changes.

```lua
local component = require("component")
local card = component.traffic_light_card

local sensors = card.listSensors()
-- sensors contains coordinate arrays: { {x,y,z}, ... }

local function isAnyTripped()
  for _, p in ipairs(sensors) do
    local ok = card.isSensorTripped(p[1], p[2], p[3])
    if ok then return true end
  end
  return false
end

-- You still need to decide which approach direction(s) you are controlling
-- and which bulb/state strings you want to use.
-- Tip: use setStateForDirection(direction, state, active, flash) to target one approach.
```

## Notes

- Bulb/state names are strict; use `states` (OC) or `listBulbTypes` (CC) to discover what a specific light supports.
- For OpenComputers, energy draw depends on distance and `trafficLightCardDrawPerBlock`.
