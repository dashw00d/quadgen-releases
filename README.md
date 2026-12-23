# QuadGen downloads

QuadGen turns a 3D model into a low-poly game mesh with baked normal, AO, colour and metal-rough maps, or into clean quads.
It is a command-line program. This repository holds only the finished downloads.

## Install (Linux x64, or WSL2 on Windows)

Needs glibc 2.43 or newer (Ubuntu 26.04). A graphics card with a current Vulkan driver makes it much faster; without one it uses the processor.

```bash
mkdir -p ~/.local/share/quadgen ~/.local/bin && cd ~/.local/share/quadgen
curl -fLO https://github.com/dashw00d/quadgen-releases/releases/latest/download/quadgen-linux-x64.tar.gz
curl -fLO https://github.com/dashw00d/quadgen-releases/releases/latest/download/SHA256SUMS
sha256sum -c SHA256SUMS && tar xzf quadgen-linux-x64.tar.gz && ln -sf "$PWD/quadgen" ~/.local/bin/quadgen
quadgen selftest
```

**To update,** run the same lines again. The `VERSION` file beside the program says which one you have.

## Use

```bash
quadgen game model.glb --out out_game --set gamemesh.triangles=3000   # out_game/07_export/model.glb
quadgen run  model.glb --out out_quads                                # out_quads/08_export/result.obj
```

The download includes the full guide (`README.md`) and every setting (`SETTINGS-game.md`, `SETTINGS-quads.md`).
