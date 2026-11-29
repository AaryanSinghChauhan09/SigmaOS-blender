# SigmaOS-blender

SigmaOS integration for the Blender 3D creation suite: package management, user-preference deployment, and lifecycle helpers.

## Commands

The component entry point is `bin/sigmaos-blender`:

```bash
sigmaos-blender install   # install blender via pacman, seed user prefs
sigmaos-blender deploy    # copy config/userpref.blend to ~/.config/blender
sigmaos-blender status    # check binary + config presence
sigmaos-blender remove    # remove package (see script for exact behavior)
```

## Layout

- `bin/sigmaos-blender` — lifecycle CLI (install/deploy/status)
- `config/userpref.blend` — SigmaOS default user preferences, deployed to `~/.config/blender/`
- `test.sh` — syntax + metadata + isolated-HOME lifecycle checks
- `wiki/` — component documentation staging

## Testing

```bash
./test.sh
```

## See Also

- [SigmaOS-craft-3d](../SigmaOS-craft-3d/README.md) — 3D creation launcher
- [SigmaOS-creative-tools-complete](../SigmaOS-creative-tools-complete/README.md) — creative suite bundle
