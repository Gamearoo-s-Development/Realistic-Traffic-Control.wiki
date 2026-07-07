# `traffic_light_card` Peripheral API (ComputerCraft)

The `traffic_light_card` is a ComputerCraft peripheral provided by Realistic Traffic Control. It’s exposed by the Traffic Light Control Box when a card is installed.

## Finding and wrapping the peripheral

```lua
-- Replace "left" with whatever side your wired modem/peripheral is on.
print(peripheral.getType("left")) --> "traffic_light_card"

local card = peripheral.wrap("left")
```

## Available methods

### `listBlockPos()`
Returns the position of the control box this peripheral belongs to.

```lua
local pos = card.listBlockPos()
print(pos) -- "BlockPos{x=123, y=64, z=456}"
```

### `listTrafficLights()`
Returns a list of all traffic lights connected to the control box (both NS and WE).

```lua
local lights = card.listTrafficLights()
-- Example: { "BlockPos{x=124, y=64, z=456}", "BlockPos{x=125, y=64, z=457}" }
```

### `listBulbTypes(posString)`
Returns the bulb types present on the traffic light at `posString`.

```lua
local bulbs = card.listBulbTypes(lights[1])
-- Example: { "Red", "Yellow", "Green", "GreenArrowLeft" }
```

### `setTrafficLightState(posString, bulbType, on, flash)`
Sets a bulb state on the traffic light at `posString`.

- `posString`: use a value returned from `listTrafficLights()` (e.g. `"BlockPos{x=..., y=..., z=...}"`)
- `bulbType`: must match an enum name exactly (e.g. `"Red"`, `"GreenArrowLeft"`, `"DontCross"`)
- `on`: boolean
- `flash`: boolean

```lua
local ok, err = card.setTrafficLightState(lights[1], "Red", true, false)
if not ok then print(err) end
```

Returns:

```lua
true
-- or
false, "reason"
```

### `clearTrafficLightState(posString)`
Turns off all bulbs on the specified traffic light.

```lua
card.clearTrafficLightState(lights[1])
```

Returns `true` or `false`.

## Pedestrian queue helpers

### `queueNorthSouthPed()` / `queueWestEastPed()`
Queues a pedestrian phase on the control box.

```lua
card.queueNorthSouthPed()
```

### `isNorthSouthPedQueued()` / `isWestEastPedQueued()`
Returns whether a pedestrian phase is currently queued.

```lua
print(card.isNorthSouthPedQueued())
```

### `listPedButtons()`
Returns a table of paired pedestrian button positions grouped by axis:

- `northSouth` — buttons paired for the North/South pedestrian phase
- `westEast` — buttons paired for the West/East pedestrian phase

Each entry is a `BlockPos{...}` string (same format as `listTrafficLights()`).

```lua
local buttons = card.listPedButtons()
for _, pos in ipairs(buttons.northSouth) do
  print("NS button:", pos)
end
for _, pos in ipairs(buttons.westEast) do
  print("WE button:", pos)
end
```

## Examples

Copy-paste scripts: [CC-Examples](CC-Examples)

