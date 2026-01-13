# FAQ

## Where is the config file?

In your instance directory:

- `config/realistictrafficcontrol.cfg`

See: [Configuration](Configuration)

## Where do sign packs go?

In your instance directory:

- `tc_signpacks/`

See: [Making-a-Custom-Sign-Pack](Making-a-Custom-Sign-Pack) and [Sign-Pack-Troubleshooting](Sign-Pack-Troubleshooting)

## How do I reload the config without restarting?

Use:

- `/realistictrafficcontrol configreload`

See: [Commands](Commands)

## Why doesn’t my OpenComputers card work?

- Make sure OpenComputers is installed.
- Put the card in a card slot.
- Check `component.list()` for `traffic_light_card`.

See: [OpenComputers-and-Traffic-Lights](OpenComputers-and-Traffic-Lights)

## Why doesn’t my ComputerCraft peripheral show up?

- Ensure ComputerCraft is installed.
- Verify the side with `peripheral.getType(side)`.
- The peripheral type should be `traffic_light_card`.

See: [ComputerCraft-Docs](ComputerCraft-Docs)

## My sensors don’t trigger vehicles

- Add the vehicle entity class name to `traffic_lights.sensorClasses`.
- Consider increasing `traffic_lights.sensorScanHeight`.

See: [Sensors-Guide](Sensors-Guide)
