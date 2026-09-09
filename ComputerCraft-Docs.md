# ComputerCraft and the Control Box

If **ComputerCraft** is installed, every **Traffic Light Control Box** can be used as a peripheral named `traffic_light_card`.

You do **not** put an OpenComputers card in the box for this. Wire or place a computer next to the control box (or use a modem on a side), then wrap the peripheral.

OpenComputers uses a separate **Traffic Light Card item**. That API is different: [OpenComputers-and-Traffic-Lights](OpenComputers-and-Traffic-Lights).

## Connect to the box

```lua
-- Change "left" to the side your computer/modem sees the box on
print(peripheral.getType("left"))  -- should print traffic_light_card

local box = peripheral.wrap("left")
```

## What you can do

### List the box position

```lua
print(box.listBlockPos())
-- Example: BlockPos{x=123, y=64, z=456}
```

### List paired traffic lights

```lua
local lights = box.listTrafficLights()
-- Table of position strings for every light on N/S and W/E
```

### See which bulbs a light has

```lua
local bulbs = box.listBulbTypes(lights[1])
-- Example: Red, Yellow, Green, GreenArrowLeft
```

Names must match exactly (capitalization matters).

### Turn a bulb on or off

```lua
local ok, err = box.setTrafficLightState(lights[1], "Red", true, false)
-- position, bulb name, on/off, flash
if not ok then print(err) end
```

### Clear a light

```lua
box.clearTrafficLightState(lights[1])
```

Turns all bulbs off on that light.

## Pedestrian helpers

```lua
box.queueNorthSouthPed()
box.queueWestEastPed()

print(box.isNorthSouthPedQueued())
print(box.isWestEastPedQueued())
```

### List ped buttons on the box

```lua
local buttons = box.listPedButtons()
-- buttons.northSouth and buttons.westEast are lists of position strings

for _, pos in ipairs(buttons.northSouth) do
  print("NS button:", pos)
end
```

## Tips

- Pair lights to the box with the **Tuner** first, or `listTrafficLights()` will be empty.
- ComputerCraft here works **one light at a time**. OpenComputers also has “whole direction at once” helpers.
- Ready-made scripts: [CC-Examples](CC-Examples)

## Related

- Control box GUI: [Traffic-Light-Control-Box](Traffic-Light-Control-Box)
- More patterns: [Automation-Cookbook](Automation-Cookbook)
