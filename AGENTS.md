# AGENTS.md

## Cursor Cloud specific instructions

This repo is a single C++/OpenGL desktop game ("Serene Waters") built on the 15-466
"NEST" base code. There is one product: the `dist/game` executable. There is no
web/backend service and no automated test suite in this repo.

### Dependencies (already provisioned in the VM snapshot)
- `nest-libs` v0.14 (SDL3, glm, libpng, zlib, ...) is extracted at `/nest-libs/linux`,
  i.e. the `../nest-libs/<os>` sibling path the `Maekfile.js` expects. The update script
  re-fetches it only if missing.
- System libraries `libgl-dev` and `libasound2-dev` are installed (matches the Linux CI
  in `.github/workflows/build-workflow.yml`).

### Build / lint / run (standard commands live in `README.md`)
- Build: `node Maekfile.js` (from repo root). This builds `dist/assets` and `dist/game`.
  Delete `maek-cache.json` to force a full rebuild.
- Lint: there is no separate linter. The Maek build uses `-Wall -Werror`, so warnings fail
  the build and act as the lint gate. A `.clang-format` (Google/indent 4) is provided for
  formatting.
- Tests: none in this repo. Do not expect a test target.
- Asset pipeline: `./dist/assets` regenerates `dist/game.sprites` from `goldfish.png`
  (see `README.md`). Run it after changing art or `load_assets.cpp`.

### Running the GUI game (non-obvious)
- A VNC X server is available on `DISPLAY=:1`; rendering uses Mesa/llvmpipe software GL,
  which is sufficient for this game's OpenGL 3.3 core profile.
- Run with: `DISPLAY=:1 XDG_RUNTIME_DIR=/tmp/xdg ./dist/game` (create `/tmp/xdg`, `chmod 700`
  first). Without `XDG_RUNTIME_DIR` SDL prints a warning but still runs. The vsync warnings
  are harmless under software GL.
- Keyboard input: sending single `xdotool key` taps barely moves the fish. Use held keys —
  `xdotool keydown --window <id> Right; sleep 1; xdotool keyup --window <id> Right` — and
  target the window explicitly (`xdotool search --name "serene waters"`). Focus the window
  first with `xdotool windowactivate --sync <id>`.
- Evidence capture: `scrot` screenshots of the framebuffer are reliable. Screen video
  recording of this software-rendered GL window can capture stale/static frames, so prefer
  screenshots plus the window-title score readout (`xdotool getwindowname <id>`), which shows
  the eaten-seaweed counter `[★.../☆...]`.
