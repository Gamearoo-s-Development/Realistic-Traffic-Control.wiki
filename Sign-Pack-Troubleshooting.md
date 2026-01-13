# Sign Pack Troubleshooting (Deep Dive)

This page is a deeper companion to [Troubleshooting](Troubleshooting).

## Quick checklist

- Zip file ends with `.zip`.
- `signs.json` is at the **root** of the zip.
- Textures are present at `/<type>/<filename>.png` in the zip.
- `pack_id` is a valid UUID and is **unique** across installed packs.

## Zip layout (required)

Example:

```
MyPack.zip
├─ signs.json
├─ square/
│  ├─ my_sign.png
│  └─ back.png
└─ rectangle/
   └─ speed_limit.png
```

The mod loads textures by mapping them to internal resources like:

- `textures/blocks/signs/<pack_id>/<type>/<filename>`

Inside the zip, that means it expects the entry path:

- `<type>/<filename>`

## `signs.json` requirements

### Pack header

Required:

- `name` (string)
- `pack_id` (UUID string)
- `signs` (array)

Optional:

- `author` (string)
- `types` (object mapping `type` → friendly name)

### Each sign

Required:

- `id` (UUID string)
- `name` (string)
- `type` (string) — must match the folder name in the zip
- `front` (string) — filename inside the type folder

Optional:

- `back` (string, defaults to `back.png`)
- `tooltip` (string)
- `note` (string)
- `halfheight` (boolean)
- `textlines` (array)

### Common JSON mistakes

- Wrong key casing:
  - Use `textlines`, `xscale`, `yscale` (lowercase).
- Invalid `valign`:
  - Valid values are `top`, `center`, `bottom`.
- Duplicate IDs:
  - `pack_id` must be unique per pack.
  - Each sign `id` should be unique.

## Hot reload

You can hot reload sign packs in-game via:

- `F3 + ]`

## Debugging via logs

If signs don’t appear:

- Check client logs for errors about parsing `signs.json` or missing images.
- Missing image errors usually include the expected `<type>/<filename>`.
