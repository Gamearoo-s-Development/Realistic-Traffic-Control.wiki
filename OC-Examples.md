# OpenComputers Examples (RTC)

These examples use the **OpenComputers component** `traffic_light_card` (Traffic Light Card item in a computer).

API reference: [OpenComputers-and-Traffic-Lights](OpenComputers-and-Traffic-Lights)

## Setup / quick sanity check

```lua
local component = require("component")
local card = component.traffic_light_card

local ids = card.listBlockIDs()
print("paired lights:", #ids)
```

## Example: Print available state names

OpenComputers exposes available state strings on `card.states`.

```lua
local component = require("component")
local card = component.traffic_light_card

for name, _ in pairs(card.states) do
  print(name)
end
```

## Example: List approach directions and paired lights

```lua
local component = require("component")
local card = component.traffic_light_card

for _, dir in ipairs(card.listDirections()) do
  print("direction:", dir)
end

for _, light in ipairs(card.listPairedLights()) do
  print(light.x, light.y, light.z, light.direction)
end
```

## Example: Set all lights on one approach to steady red

```lua
local component = require("component")
local card = component.traffic_light_card

local ok, err = card.clearStatesForDirection("north")
if not ok then error(err) end

ok, err = card.setStateForDirection("north", "Red", true, false)
if not ok then error(err) end
```

## Example: Read bulb states for one approach

```lua
local component = require("component")
local card = component.traffic_light_card

local ok, statesById = card.getStatesForDirection("west")
if not ok then error(statesById) end

for id, states in pairs(statesById) do
  print("light id:", id)
  for name, info in pairs(states) do
    print("  ", name, info.active, info.flash)
  end
end
```

## Example: Set all paired lights to steady red

```lua
local component = require("component")
local card = component.traffic_light_card

local ids = card.listBlockIDs()
assert(#ids > 0, "No paired traffic lights")

for _, id in ipairs(ids) do
  local ok, err = card.clearStates(id)
  if not ok then error(err) end

  ok, err = card.setState(id, "Red", true, false)
  if not ok then error(err) end
end
```

## Example: Read back active states from a light

```lua
local component = require("component")
local card = component.traffic_light_card

local ids = card.listBlockIDs()
assert(#ids > 0, "No paired traffic lights")

local ok, states = card.getStates(ids[1])
if not ok then error(states) end

for name, info in pairs(states) do
  -- Depending on your OC Lua version, you may need: info["active"], info["flash"]
  print(name, info.active, info.flash)
end
```

## Example: Sensor-driven “hold green while occupied” (pattern)

High level:

- Pair sensors to the card (right-click sensors with the card).
- Use `listSensors()` and `isSensorTripped(...)` to decide whether to hold/extend a phase.

```lua
local component = require("component")
local card = component.traffic_light_card

local sensors = card.listSensors()

local function anySensorTripped()
  for _, p in ipairs(sensors) do
    -- p is {x,y,z}
    if card.isSensorTripped(p[1], p[2], p[3]) then
      return true
    end
  end
  return false
end

-- This example only shows demand detection.
-- You still choose which paired light IDs you control and which states you set.
```

## Example: Trigger a paired pedestrian button

```lua
local component = require("component")
local card = component.traffic_light_card

local buttons = card.listPedButtons()
assert(#buttons > 0, "No paired pedestrian buttons")

local b = buttons[1] -- {x,y,z}
local ok, msg = card.pressPedButton(b[1], b[2], b[3])
print(ok, msg)
```

## Notes

- Some methods draw energy; see the **Power Usage** section in [OpenComputers-and-Traffic-Lights](OpenComputers-and-Traffic-Lights).
- State names are strict. Prefer `card.states` over guessing.
- For intersections with multiple heads per approach, prefer `listDirections()` / `setStateForDirection(...)` over looping every light ID.
