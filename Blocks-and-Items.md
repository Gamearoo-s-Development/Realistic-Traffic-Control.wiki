# Blocks & Items Overview

This is a quick reference for **what each block/item is** and where it fits.

## Blocks

### Traffic lights

- `traffic_light`, `traffic_light_hoz`
- `traffic_light_1`, `traffic_light_2`, `traffic_light_2_hoz`
- `traffic_light_4`, `traffic_light_4_hoz`
- `traffic_light_5`, `traffic_light_5_hoz`, `traffic_light_5_upper`
- `traffic_light_6`, `traffic_light_7`, `traffic_light_8`
- `traffic_light_doghouse`

These are the placeable traffic light blocks. Most traffic light variants are built using **frames** + **bulbs** items.

Frame GUI, approach facing, and placement: [Traffic-Light-Frames](Traffic-Light-Frames)

### Control + logic

- `traffic_light_control_box`
  - Central controller block.
  - Opens a GUI when right-clicked.
  - GUI options: [Traffic-Light-Control-Box](Traffic-Light-Control-Box)
  - Exposes ComputerCraft peripheral `traffic_light_card` when CC is present (see [ComputerCraft-Docs](ComputerCraft-Docs)).
  - Example scripts: [CC-Examples](CC-Examples), [OC-Examples](OC-Examples)

### Sensors + pedestrian

- `traffic_sensor_left`, `traffic_sensor_straight`, `traffic_sensor_right`
  - Placeable sensor blocks intended for vehicle/entity detection (exact logic depends on automation/integration).
  - Configuration: `traffic_lights.sensorScanHeight` and `traffic_lights.sensorClasses` (see [Configuration](Configuration)).
- `redstone_sensor`
  - Emits redstone (15) when any entities are detected in its scan volume.
- `pedestrian_button`
  - Plays a sound when pressed.
  - Can queue pedestrian phases on paired control boxes.

### Poles, signs, and street furniture

- Poles: `pole`, `wood_pole`, `plus_pole`, `t_pole`, `d_pole`, `dh_pole`, `c_pole`, `h_pole`, `ch_pole`, `u_t_pole`, `horizontal_pole`
- Anchoring: `wire_anchor`
- Signs: `sign`, `street_sign`
- Workzone: `cone`, `channelizer`, `drum`
- Barriers: `type_3_barrier`, `type_3_barrier_right`, `concrete_barrier`
- Lighting: `street_light_single`, `street_light_double`, `light_source`

### Railroad crossing

- `crossing_gate_base`

## Items

### Tools

- `screwdriver`
  - Rotates RTC blocks. **Sneak + use** on a placed traffic light to cycle **approach facing** (`Auto` → `N` → `S` → `E` → `W`). See [Traffic-Light-Frames](Traffic-Light-Frames).
- `wire_cutter`
- `cover_hook`
- `crossing_relay_tuner`

### Traffic light building parts

- Bulbs: `traffic_light_bulb`
- Frames — see [Traffic-Light-Frames](Traffic-Light-Frames) for GUI options, approach facing, and variants:
  - `traffic_light_frame`, `traffic_light_hoz_frame`
  - `traffic_light_1_frame`, `traffic_light_2_frame`, `traffic_light_2_hoz_frame`
  - `traffic_light_4_frame`, `traffic_light_4_hoz_frame`
  - `traffic_light_5_frame`, `traffic_light_5_hoz_frame`, `traffic_light_doghouse_frame`
  - `traffic_light_6_frame`, `traffic_light_7_frame`, `traffic_light_8_frame`

### Automation/integration

- `traffic_light_card`
  - OpenComputers card (tiered + creative variants) when OpenComputers integration is installed.
  - Also used for pairing sensors/ped buttons for OC automation (see [OpenComputers-and-Traffic-Lights](OpenComputers-and-Traffic-Lights)).

## Next steps

- Sensors & entity detection: [Sensors-Guide](Sensors-Guide)
- Server configuration and signpacks: [Server-Admin-Guide](Server-Admin-Guide)
