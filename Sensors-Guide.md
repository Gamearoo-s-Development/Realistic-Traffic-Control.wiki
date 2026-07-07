# Sensors Guide

Realistic Traffic Control includes multiple ways to detect entities/vehicles.

## Traffic sensor blocks

Blocks:

- `traffic_sensor_left`
- `traffic_sensor_straight`
- `traffic_sensor_right`

These are placeable sensor blocks (directional) intended to represent lane sensors.

### Configuration that affects sensor detection

In `config/realistictrafficcontrol.cfg`:

- `traffic_lights.sensorScanHeight`
  - How far up (in blocks) sensors should scan for entities.
  - Default: `5`
- `traffic_lights.sensorClasses`
  - List of entity class names that should trip sensors.
  - Default includes several common vehicle-mod entity classes (plus some vanilla mobs).

See: [Configuration](Configuration)

### How to add a new vehicle mod

1. Reproduce the scenario in-game (spawn/drive the vehicle).
2. Identify the entity’s Java class name.
3. Add the full class name to `traffic_lights.sensorClasses`.
4. Reload config or restart.

If you don’t know the class name, a common approach is to use a dev/logging tool or a small script/modpack utility to print `entity.getClass().getName()`.

## Redstone sensor block

Block:

- `redstone_sensor`

Behavior:

- Outputs weak redstone power **15** when any entity is detected in its scan box.
- Updates its state about every **5 ticks**.
- Scan volume is a 3×13×3-ish box around the block (roughly 1 block out horizontally, 6 down, 7 up).

Use this when you want simple vanilla-redstone integration.

## Pedestrian button

Block:

- `pedestrian_button`

Behavior:

- When pressed, queues a pedestrian phase on any paired control boxes.
- Pairing is stored on the button’s tile entity; if a paired control box is missing it is cleaned up.

## OpenComputers sensor access

If you use OpenComputers automation, the `traffic_light_card` component supports:

- Pairing sensors to the card: `pairSensor(...)`
- Listing sensors: `listSensors()`
- Querying sensor state: `isSensorTripped(...)`
- Controlling lights by approach direction: `listDirections()`, `setStateForDirection(...)`, etc.

See: [OpenComputers-and-Traffic-Lights](OpenComputers-and-Traffic-Lights)
