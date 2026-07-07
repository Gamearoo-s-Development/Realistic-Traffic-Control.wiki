# Examples

More scripts:

- ComputerCraft: [CC-Examples](CC-Examples)
- OpenComputers: [OC-Examples](OC-Examples)

## ComputerCraft: all-red then green

```lua
local card = peripheral.wrap("left")
local lights = card.listTrafficLights()

-- all red
for _, pos in ipairs(lights) do
  card.clearTrafficLightState(pos)
  card.setTrafficLightState(pos, "Red", true, false)
end

sleep(5)

-- green
for _, pos in ipairs(lights) do
  card.clearTrafficLightState(pos)
  card.setTrafficLightState(pos, "Green", true, false)
end
```

## ComputerCraft: queue pedestrian

```lua
local card = peripheral.wrap("left")
card.queueNorthSouthPed()
print("Queued NS ped")
```

## OpenComputers: set red on one approach direction

```lua
local component = require("component")
local card = component.traffic_light_card

local ok, err = card.clearStatesForDirection("north")
if not ok then error(err) end

ok, err = card.setStateForDirection("north", "Red", true, false)
if not ok then error(err) end
```

## OpenComputers: set a state on first paired light

```lua
local component = require("component")
local card = component.traffic_light_card

local ids = card.listBlockIDs()
assert(#ids > 0, "No paired lights")

local ok, err = card.setState(ids[1], "Red", true, false)
if not ok then error(err) end
```

## OpenComputers: read active states

```lua
local component = require("component")
local card = component.traffic_light_card

local ids = card.listBlockIDs()
local ok, states = card.getStates(ids[1])
if not ok then error(states) end

for name, info in pairs(states) do
  -- info is a value object with fields accessed via info.active/info.flash in OC
  -- depending on your OC Lua version, you may need: info["active"], info["flash"]
  print(name, info.active, info.flash)
end
```
