# Dark Fantasy Sword

Custom weapon asset for **Mount & Blade II: Bannerlord**.

> Work in progress — modeling, texturing, and integration via the TaleWorlds Modding Kit.

## Status

Project scaffolding only — modeling not started.

## Pipeline

1. **Modeling & UV** — Blender 5.1
2. **Texturing** — Photoshop 2025 (PBR : albedo / normal / roughness / metallic)
3. **Import & packaging** — TaleWorlds Modding Kit → `.tpac`
4. **Integration** — Bannerlord `Modules/DarkFantasySword/`

## Planned layout

```
src/        Blender sources (.blend)
textures/   PBR maps
exports/    FBX intermediates (gitignored)
mod/        Bannerlord module XMLs + .tpac
```

## License

TBD.
