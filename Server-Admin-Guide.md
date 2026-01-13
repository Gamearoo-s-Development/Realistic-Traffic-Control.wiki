# Server Admin Guide

This page focuses on running Realistic Traffic Control on servers (Forge 1.12.2).

## Install checklist

- Install the mod on the **server**.
- Install the mod on **clients** (required for blocks, models, GUIs).
- If you use optional integrations:
  - Install OpenComputers/ComputerCraft on both sides as needed.

## Key folders

In the server root (instance directory):

- `config/realistictrafficcontrol.cfg`
- `tc_signpacks/` (custom sign pack `.zip` files)

## Applying config changes

- Safest: restart the server.
- Supported in-game command:
  - `/realistictrafficcontrol configreload`

See: [Commands](Commands)

## Sign pack distribution strategy

Custom sign packs are `.zip` files in `tc_signpacks/`.

Recommendations:

- Keep a canonical copy of each signpack zip (with versioning in filename).
- Distribute the exact same zips to players.
- Avoid duplicate `pack_id` values across installed signpacks.

Deep dive: [Sign-Pack-Troubleshooting](Sign-Pack-Troubleshooting)

## Performance notes

- Sensor scanning and automation can add load depending on how many sensors/lights you manage.
- Start with default config values and tune after observing TPS.

## Permissions

Commands are generally intended for admins/OPs.
