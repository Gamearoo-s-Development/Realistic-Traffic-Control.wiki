# Sensors Guide

Ways to detect cars, trains, players, and other entities so your lights can react.

## Pairing sensors to a control box

1. Hold the **Tuner**.
2. Right-click the **Traffic Light Control Box**.
3. Right-click the sensor (or pedestrian button) to link it.
4. Click again to unlink.

Once a sensor or ped button is linked, the control box switches to **Automatic Mode**. See [Traffic-Light-Control-Box](Traffic-Light-Control-Box).

## Traffic sensors (left / straight / right)

Place these on the road like lane detectors. Face them the way traffic approaches.

They look for entities in a volume above/around the block. What counts as a “hit” is controlled in config.

### Config you’ll care about

In `config/realistictrafficcontrol.cfg`:

**sensorScanHeight** (under traffic lights)  
How many blocks upward the sensor checks. Default is `5`.

**sensorClasses**  
List of entity types that trip the sensor. The default list already covers several common vehicle mods and some vanilla mobs.

See [Configuration](Configuration).

### Adding another vehicle mod

If a mod’s cars don’t trip sensors:

1. Drive or spawn the vehicle.
2. Find its entity class name (ask the mod author, check their docs, or use a helper that prints entity class names).
3. Add that full name to `sensorClasses`.
4. Run `/realistictrafficcontrol configreload` or restart.

## Redstone sensor

A simple detector that outputs **redstone 15** when something is in its scan box.

- Updates every few ticks.
- Scan area is roughly a tall box around the block (about 1 block out sideways, several blocks up and down).

Use this when you want vanilla redstone, not the control box automator.

## Pedestrian button

Press it to request a walk phase on any control boxes it’s paired to.

Pair it with the Tuner the same way as sensors. Missing control boxes get cleaned up automatically.

## Using sensors from OpenComputers

With a Traffic Light Card in a computer you can:

- Pair sensors to the card (`pairSensor`)
- List them (`listSensors`)
- Check if one is tripped (`isSensorTripped`)
- Drive lights by direction (`listDirections`, `setStateForDirection`, …)

Full list: [OpenComputers-and-Traffic-Lights](OpenComputers-and-Traffic-Lights)
