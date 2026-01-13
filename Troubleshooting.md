# Troubleshooting

Looking for more detail?

- Sign packs: [Sign-Pack-Troubleshooting](Sign-Pack-Troubleshooting)
- Sensors: [Sensors-Guide](Sensors-Guide)

## Sign packs don’t show up

- Ensure the file is a `.zip` (not a folder) and contains `signs.json` at the **root** of the zip.
- Place the zip in your instance `tc_signpacks/` folder (sibling to `config/` and `mods/`).
- Check the log for parsing or missing texture errors.

Common mistakes:
- Wrong key casing: the loader uses `textlines`, `xscale`, `yscale` (lowercase).
- Missing required fields per sign: `id`, `name`, `type`, `front`.
- Texture file not found at `/<type>/<front>` inside the zip.

## ComputerCraft peripheral not found

- Confirm you’re using the correct side name with `peripheral.getType(side)`.
- The peripheral type should be `traffic_light_card`.
- Ensure the control box/card is installed and the CC integration is present in the pack.

## OpenComputers component not found

- Confirm OpenComputers is installed and the card is in a card slot.
- In Lua, check `component.list()` and look for `traffic_light_card`.

## “Not enough energy” (OpenComputers)

- Your computer’s internal buffer must have enough energy for the call.
- Reduce distance between the computer and the target light, or reduce `trafficLightCardDrawPerBlock` in `config/realistictrafficcontrol.cfg`.

## Sensors never trip

- Verify the entity types in your pack are included in `traffic_lights.sensorClasses`.
- Increase `traffic_lights.sensorScanHeight` if entities are taller or riding above the sensor hitbox.
