# AGENTS.md

## Cursor Cloud specific instructions

This is a single C++/OpenGL/SDL3 game ("Serene Waters") from the CMU 15-466 course, built
with the `Maek` build system (`Maekfile.js`, run with `node`). See `README.md` and `NEST.md`
for the game design and the canonical build instructions.

### Dependencies (handled by the update script)
- The build depends on the prebuilt **`nest-libs`** bundle (SDL3, glm, libpng, zlib, ...).
  `Maekfile.js` hardcodes its path as `../nest-libs/<os>`, which resolves to **`/nest-libs/linux`**
  (sibling of `/workspace`, i.e. under `/`). The update script downloads/extracts nest-libs
  `v0.14` there if missing.
- System libraries `libgl-dev` and `libasound2-dev` are required to compile/link. `xvfb`,
  `libgl1-mesa-dri`, `mesa-utils`, and `xdotool` are installed for headless running/testing.
  These are baked into the VM image, so the update script does not reinstall them.

### Build (this is also the lint/test gate)
- Build everything from the repo root: `node Maekfile.js` (use `-q` to stop on first error,
  `-v` for verbose). Outputs `dist/assets` and `dist/game`.
- There is no separate lint or unit-test suite. The compiler runs with `-Wall -Werror -std=c++20`
  (see `Maekfile.js`), so a clean build *is* the lint/strictness gate. The repo also ships a
  `.clang-format` if you want to format-check.
- Maek caches by content hash in `maek-cache.json`; delete that file to force a full rebuild.

### Asset pipeline
- `dist/assets` regenerates `dist/game.sprites` from `goldfish.png`. It reads `goldfish.png`
  from the **current working directory** and writes to **`./dist/game.sprites`**, so it must be
  run from the repo root: `./dist/assets`. The game loads `game.sprites` from next to the
  `dist/game` binary (via `data_path`).

### Running the game (headless)
- The game opens an SDL3 window needing an **OpenGL 3.3 core** context. There is no physical
  display, so run it under Xvfb with Mesa software rendering:
  ```bash
  export LIBGL_ALWAYS_SOFTWARE=1 GALLIUM_DRIVER=llvmpipe
  Xvfb :99 -screen 0 1280x1024x24 &
  cd dist && DISPLAY=:99 ./game
  ```
  The harmless `XDG_RUNTIME_DIR ... not set` and `couldn't set vsync` messages can be ignored
  (set `XDG_RUNTIME_DIR=/tmp/xdg` to silence the first).
- The game loops forever; stop it by killing its PID.
- Controls: arrow keys move the goldfish; eating drifting seaweed increments the score shown in
  the **window title** (`serene waters [★...☆...]`). To drive input headlessly with `xdotool`,
  use **real XTEST events** (`xdotool windowfocus <wid>; xdotool keydown/keyup Right`) — do NOT
  use `xdotool key --window <wid>` (those synthetic XSendEvent keys do not move the player,
  though seaweed still drifts and can collide). Read the live score with
  `xdotool getwindowname <wid>`.

### Notes
- `dist/assets` and `dist/game.sprites` are tracked in git; `dist/game` is gitignored. Avoid
  committing rebuilt binaries (e.g. a Linux-built `dist/assets`) unless that is the intent.
- Newer GCC (this image has g++ 13) is stricter than the original macOS/clang toolchain. The
  source has been made portable so it builds clean under `-Wall -Werror` on Linux.
