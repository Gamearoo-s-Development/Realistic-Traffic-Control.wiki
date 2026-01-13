# Compatibility Matrix

## Minecraft / Forge

- Minecraft: `1.12.2`
- Forge: `14.23.5.x`

## Optional integrations

| Mod | Purpose | Notes |
|-----|---------|------|
| OpenComputers | Enables `traffic_light_card` component (card automation) | Energy draw controlled by `trafficLightCardDrawPerBlock` |
| ComputerCraft | Enables `traffic_light_card` peripheral on control box | Docs: [ComputerCraft-Docs](ComputerCraft-Docs) |

## Vehicle mods and sensors

The sensor system uses a list of Java entity class names in config:

- `traffic_lights.sensorClasses`

Default config includes entries for several popular vehicle mods (plus some vanilla entities). If your vehicle mod isn’t triggering sensors, add its entity class name.

See: [Sensors-Guide](Sensors-Guide)

## Sign Pack Maker

- Windows 10/11 app: https://signs.gamearoo.dev/app/
- Web UI (Linux/macOS or any platform): https://signs.gamearoo.dev
