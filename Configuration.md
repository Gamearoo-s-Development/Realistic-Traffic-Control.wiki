# Configuration

All settings are stored in your instance `config/realistictrafficcontrol.cfg`.

If you change config values, you can usually apply them by restarting the game/server.

On servers, you can also try reloading via the command documented here:

- [Commands](Commands)

## `computer_craft`

### `ccPeripheralEnergyCost`
- Controls the simulated “energy cost” for ComputerCraft peripheral method calls.
- Default: `0.01`

## `open_computers`

### `trafficLightCardDrawPerBlock`
- Energy draw factor used by the OpenComputers `traffic_light_card` component.
- Default: `0.01`
- Current implementation uses squared distance for draw:

$$\text{draw} = \text{trafficLightCardDrawPerBlock} \times \text{distance}^2$$

### `trafficLightCardT1Capacity`, `trafficLightCardT2Capacity`, `trafficLightCardT3Capacity`
- Maximum number of paired traffic lights.
- Defaults:
  - T1: `20`
  - T2: `144`
  - T3: `384`

## `traffic_lights`

### `sensorScanHeight`
- How far up (in blocks) sensors scan for entities.
- Range: `0`–`10`
- Default: `5`

### `sensorClasses`
- List of entity class names that should trip sensors.
- This is modpack-dependent: vehicles from different vehicle mods have different class names.

## `general`

### `tooltipCharWrapLength`
- Tooltip wrapping length.
- Default: `256`
