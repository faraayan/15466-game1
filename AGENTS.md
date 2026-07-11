# AGENTS.md

## Cursor Cloud specific instructions

### What this is
A single standalone C++ SDL3/OpenGL desktop game, **"Serene Waters"** (built on the 15-466 "NEST" base code). You guide a goldfish with the arrow keys to eat 10 pieces of drifting seaweed. There are no servers, databases, or network services. Build/setup details live in `README.md` and `NEST.md`; the build system is `Maekfile.js` (run with `node`).

### External dependency: nest-libs
The build needs the prebuilt `nest-libs` bundle (SDL3, GLM, libpng, zlib) at `../nest-libs/<os>`, referenced from `Maekfile.js`. In this environment it lives at `/nest-libs/linux` (sibling of `/workspace`). It is NOT vendored in the repo. The update script re-downloads nest-libs v0.14 only if `/nest-libs/linux` is missing. System libs `libgl-dev` and `libasound2-dev` are required and are baked into the VM image.

### Build / lint / test / run
- **Build:** `node Maekfile.js` (from repo root) → produces `dist/game` and `dist/assets`. Use `node Maekfile.js -q -j1` to stop on first error. Delete `maek-cache.json` to force a full rebuild.
- **Lint:** there is no separate linter. The build compiles with `-std=c++20 -Wall -Werror`, so a clean `node Maekfile.js` is the lint gate. (`.clang-format` exists but clang-format is not wired into the build/CI.)
- **Tests:** there is no automated test suite.
- **Asset pipeline (optional):** run `./dist/assets` **from the repo root** to regenerate `dist/game.sprites` from `goldfish.png`. A prebuilt `dist/game.sprites` is already committed, so this is only needed when assets change.
- **Run:** `./dist/game` (opens an SDL3/OpenGL 3.3 window).

### Running headless (no physical display)
The game needs an X display and OpenGL. Software rendering via Mesa/llvmpipe is sufficient (it exposes GL 4.5, well above the required 3.3):
- Start a virtual display, e.g. `Xvfb :99 -screen 0 1280x720x24 &`, then `export DISPLAY=:99`.
- Run with `LIBGL_ALWAYS_SOFTWARE=1 ./dist/game`.
- The `XDG_RUNTIME_DIR` warning and vsync NOTEs printed at startup are harmless.
- The score/progress is shown only in the **window title** (`serene waters [★★★...]`), not on the game canvas. To see it in a screenshot/recording, run a lightweight window manager (e.g. `openbox &`) so the title bar is drawn.
- To send keyboard input to the SDL window without a real keyboard: `xdotool windowfocus <wid>` then `xdotool key <Key>` (XTEST global events). Synthetic `xdotool key --window <wid>` events tend to be ignored by SDL, so prefer focusing the window and using XTEST. Hold a direction with `xdotool keydown/keyup` for meaningful movement (a single tap barely moves the fish).

### Repo gotcha
`dist/assets` and `dist/game.sprites` are committed binaries; only `dist/game` is gitignored. Rebuilding rewrites `dist/assets`, so `git checkout -- dist/assets` after a build if you don't intend to commit it.
