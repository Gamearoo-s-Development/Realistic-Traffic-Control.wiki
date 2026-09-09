# ComputerCraft Examples

These scripts talk to a **Traffic Light Control Box** as the `traffic_light_card` peripheral (ComputerCraft). Pair lights to the box with the Tuner first.

Method list: [ComputerCraft-Docs](ComputerCraft-Docs)

## Setup / quick sanity check

```lua
-- Change side to where the control box/peripheral is connected
local side = "left"

print("type:", peripheral.getType(side))
local card = peripheral.wrap(side)

local pos = card.listBlockPos()
print("control box:", pos)

local lights = card.listTrafficLights()
print("paired lights:", #lights)
```

## Example: Discover supported bulb types per light

Different lights may have different bulb sets. This prints what each paired light supports.

```lua
local card = peripheral.wrap("left")
local lights = card.listTrafficLights()

for i, pos in ipairs(lights) do
  local bulbs = card.listBulbTypes(pos)
  print(i, pos)
  for _, name in ipairs(bulbs) do
    print("  -", name)
  end
end
```

## Example: All-red safety phase

```lua
local card = peripheral.wrap("left")
local lights = card.listTrafficLights()

for _, pos in ipairs(lights) do
  card.clearTrafficLightState(pos)
  card.setTrafficLightState(pos, "Red", true, false)
end

sleep(2)
```

## Example: Flash yellow on all lights (warning mode)

```lua
local card = peripheral.wrap("left")
local lights = card.listTrafficLights()

for _, pos in ipairs(lights) do
  card.clearTrafficLightState(pos)
  -- Flash the yellow bulb (if the light has it)
  card.setTrafficLightState(pos, "Yellow", true, true)
end
```

## Example: Queue a pedestrian phase

This queues the control box’s pedestrian handling (when supported by your intersection setup).

```lua
local card = peripheral.wrap("left")

card.queueNorthSouthPed()
print("Queued N/S pedestrian")

-- Or:
-- card.queueWestEastPed()
```

## Example: Minimal two-step cycle (green ↔ all-red)

This is intentionally simple and assumes you are manually controlling individual lights.

```lua
local card = peripheral.wrap("left")
local lights = card.listTrafficLights()

local function setAll(bulb, on, flash)
  for _, pos in ipairs(lights) do
    card.clearTrafficLightState(pos)
    card.setTrafficLightState(pos, bulb, on, flash or false)
  end
end

while true do
  setAll("Red", true, false)
  sleep(2)

  setAll("Green", true, false)
  sleep(10)
end
```

## Tips

- If a call fails, check spelling/casing: bulb names must match the enum names exactly.
- Use `listBulbTypes(pos)` to avoid guessing what a specific light supports.
- If you’re using the Control Box’s own automation GUI, see: [Traffic-Light-Control-Box](Traffic-Light-Control-Box)
