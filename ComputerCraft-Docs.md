# `traffic_light_card` Peripheral API

The `traffic_light_card` is a ComputerCraft peripheral provided by the Realistic Traffic Control mod. It allows connected computers to control and inspect traffic lights.

## Type

```lua
peripheral.getType("side") --> "traffic_light_card"
```

## Available Methods

---

### 1. `listBlockPos()`

Returns the position of the control box this card is attached to.

#### Usage

```lua
local pos = peripheral.call("traffic_light_card", "listBlockPos")
```

#### Example Output

```lua
"BlockPos{x=123, y=64, z=456}"
```

---

### 2. `listTrafficLights()`

Returns a list of all connected traffic lights (both NS and WE directions).

#### Usage

```lua
local lights = peripheral.call("traffic_light_card", "listTrafficLights")
```

#### Example Output

```lua
{
  "BlockPos{x=124, y=64, z=456}",
  "BlockPos{x=125, y=64, z=457}"
}
```

---

### 3. `setTrafficLightState(posString, bulbType, on, flash)`

Sets the state of a specific bulb on a traffic light.

#### Parameters
- `posString`: A string like `"BlockPos{x=124, y=64, z=456}"`
- `bulbType`: A string, e.g. `"Red"`, `"GreenArrowLeft"`
- `on`: `true` to turn it on, `false` to turn it off
- `flash`: `true` to enable flashing

#### Usage

```lua
peripheral.call("traffic_light_card", "setTrafficLightState", "BlockPos{x=124, y=64, z=456}", "Red", true, false)
```

#### Returns

```lua
true
-- or
false, "error message"
```

---

### 4. `clearTrafficLightState(posString)`

Turns off all bulbs on the specified traffic light.

#### Usage

```lua
peripheral.call("traffic_light_card", "clearTrafficLightState", "BlockPos{x=124, y=64, z=456}")
```

#### Returns

```lua
true
-- or
false
```

---

### 5. `listBulbTypes(posString)`

Returns a list of bulb types available on the traffic light at the given position.

#### Usage

```lua
local bulbs = peripheral.call("traffic_light_card", "listBulbTypes", "BlockPos{x=124, y=64, z=456}")
```

#### Example Output

```lua
{ "Red", "Green", "GreenArrowLeft", "YellowArrowLeft" }
```

