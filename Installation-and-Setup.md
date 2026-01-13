# Installation and Setup (1.12.2)

This wiki is for the **Minecraft Forge 1.12.2** version of Realistic Traffic Control.

## Requirements

- Minecraft `1.12.2`
- Minecraft Forge `14.23.5.x`
- Optional integrations:
  - OpenComputers (enables the `traffic_light_card` component)
  - ComputerCraft (enables the `traffic_light_card` peripheral on the control box)

## Install

1. Install Forge for 1.12.2.
2. Put the mod `.jar` into your instance `mods/` folder.
3. Launch Minecraft once to generate config and folders.

## Where files are created

Inside your instance directory (the same folder that contains `mods/`):

- `config/realistictrafficcontrol.cfg`
- `tc_signpacks/` (custom sign pack `.zip` files)

## Basic in-game setup

- Place a **Traffic Light Control Box**.
- Place traffic lights and connect/pair them to the control box (in-game pairing depends on the block/item interactions provided by the modpack/server).
- For OpenComputers/ComputerCraft automation, add the relevant card/peripheral and use the APIs documented in:
  - [OpenComputers-and-Traffic-Lights](OpenComputers-and-Traffic-Lights)
  - [ComputerCraft-Docs](ComputerCraft-Docs)

## Dedicated servers

- Install the mod on both server and client.
- Config file lives on the server under `config/realistictrafficcontrol.cfg`.
- Custom sign packs must be present on the client (textures/UI) and should also be available on the server for consistent behavior.
