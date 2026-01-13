# Commands

This page documents in-game commands provided by Realistic Traffic Control (Forge 1.12.2).

## Permissions

Commands default to Minecraft’s “admin” permission level (OP level 4) unless otherwise stated.

## `/realistictrafficcontrol`

Main command dispatcher.

### Usage

- `/realistictrafficcontrol`
- `/realistictrafficcontrol <subcommand>`

If you run it without a subcommand, it will print available subcommands.

## Subcommands

### `configreload`

Reloads the mod configuration from disk and reapplies it.

- Usage: `/realistictrafficcontrol configreload`
- Notes:
  - Reads from `config/realistictrafficcontrol.cfg`.
  - Intended for server admins (especially on dedicated servers) so you don’t have to fully restart just to apply config tweaks.

Example:

```
/realistictrafficcontrol configreload
```
