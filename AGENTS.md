# dc-halo (personal fork)

Halo: Combat Evolved for the Dreamcast. The game is C in `src/`; the asset conversion is Python in
`tools/`; `launcher/` runs the build. `docs/INDEX.md` indexes the docs, `docs/BUILD.md` covers the build,
and `docs/plans/FEATURE_GAPS.md` is the tracker.

Upstream is `JiltedValkyrie/dc-halo`. Its own `AGENTS.md` sets up a team of named sessions. Here one
session does the work, and the technical rules below still apply.

## Branches

- `main` and `staging` are copies of upstream. Do not commit to them.
- `personal` is the everyday branch: upstream, the open PR branches, and this file.
- Pull requests come from `feature/<topic>`, branched from upstream `staging`, never from `personal`.
  They leave out this file, `CLAUDE.md` and any rows of local builds in `docs/BUILDS.md`.
- Commit messages: one plain summary line of what changed and why.
- Do not push, open a pull request or issue, or force push unless asked.

## Build

- On Linux, build only through `linux/dc-halo.sh` (see `linux/README.md`): `build both` for one CDI, `cdi`
  for three CD-Rs, `gdi` for two GDIs. It runs the project's launcher
  in a rootless container. Do not use Wine.
- Leave the host alone: no `sudo`, no system packages, no `pip install` outside a venv. A missing build
  dependency goes in `linux/Containerfile`.
- Run `.ps1` scripts with `linux/dc-halo.sh shell pwsh -NoProfile -File <script>`, and Python tools with
  `linux/dc-halo.sh shell tools/bin/build-venv/bin/python <script>`.
- Build images from a clean committed tree. Do not edit tracked files while one builds. Never overwrite an
  old image. `linux/dc-halo.sh` lists the images made here in `builds.md` beside them, not in `docs/BUILDS.md`.
- Rebuild all maps in one run, and stage the disc after every map is finished.
- `src/version.h` holds the campaign and multiplayer percent. Upstream decides it (`docs/VERSIONING.md`).

## Checks

- Run the tests for the files you changed, plus `tests/test_no_local_paths.py`. If shared code changed, add
  `test_a10_frozen_golden` and `test_a10_bridge_isolation`. Run the full suite only for a broad change.
- Use `tools/run_tests.py --modules <names>`: at most 4 shards, at low priority. If a module runs out of
  memory, run it again alone and say so.
- A skipped test tested nothing; say which skipped.
- The tests cannot prove the game runs. Booting an image is the owner's to do; do not start an emulator.

## Writing

- Plain English in chat, docs, comments and commits. Short and direct, no filler, emoji or em dashes.
- Say what a thing does first, then how. Keep every name, number, path and command exact.
- State only what was seen or tested, and mark what was not. Say it once, for the thing it concerns; do not
  add a general "not run on a console" line to everything.
- Comments explain the code, not its history. No session names, dates or tracker essays.
- No local paths, user names or scratch paths in committed text. Use a config key such as `OPENCE_SOURCE`.
- `README.md` says what the project is and how to build it. No feature detail.
- When a change opens, closes or alters a feature or bug, update its `FEATURE_GAPS.md` row in the same
  change. Status: DONE, CODED (needs a boot), PARTLY, OPEN, DEPARTURE (with the reason) or PARKED.
- Finished notes move to `docs/archive/<category>/`; they are not deleted.

## Changes

- Small and working beats ambitious and broken.
- Changes must keep working on Windows, on Linux, and for every play mode (emulator, GDEMU, CD-R, GD-ROM).
- Nothing is deleted or overwritten without asking, with the exact path and size. Approved deletions go to
  the trash. The build may rewrite its own output in `assets_build/` and `build/`.
- No symlinks into shared folders.

## OpenCE is the reference

- The source is `OPENCE_SOURCE` in `config/config.local`: not halo-re, not memory, not a guess.
- Before changing gameplay, UI, pause and resume, audio, animation or resource loading, trace the OpenCE
  function and its caller, and give the source path in the docs or the change description.
- Depart from it only for Dreamcast correctness, hardware limits or performance. State the limit, make the
  smallest change, and record what still differs in a DEPARTURE row.
- If the evidence is missing, say so. Keep facts, guesses and adaptations apart.
- halo-64 can suggest optimisations but does not overrule OpenCE. Debug tools must not change gameplay.
- Networking (server list, join, protocol, lobby, versions) follows Chupathingy's Delta spec and licence
  only. OpenCE still decides the gameplay rules of a match.
- If `HALO2_DECOMP` is set, record every Halo 2 address, struct or constant you use in that clone, on
  branch `dce-notes`, in `docs/dce_notes/`, the same day. Never push that clone.

## Dreamcast code

- SH4ZAM first for all maths, then KOSMOS Maths. Both come only through the `third_party/SH4DER-PVR` pin.
  Write a loop by hand only when neither has the routine, and say so. A general new routine belongs in
  KOSMOS Maths.
- The player movement code stays exact: only bit-identical routines there. Elsewhere speed matters more
  than errors nobody can see.
- No `memcpy`, `memset` or `pvr_prim`. Use `shz_memcpy*` or `shz_sq_memcpy32` (`sh4zam/shz_mem.h`), and
  store queues or SH4DER-PVR DMA for VRAM.
- Align every read and write: 2 bytes on 2, 4 on 4, 8 on 8, SIMD and store queues on 32. An unaligned access
  locks up a real SH4, while emulators forgive it. Never cast a disc buffer, blob offset or packed struct to
  a wider pointer; copy it with SH4ZAM.
- Use KallistiOS for hardware (PVR, store queues, DMA, VRAM, timers, input), by its fastest path. Meshes over
  100 vertices and full-screen passes use direct rendering, not vertex-by-vertex submission.
- Nothing slow per frame: no `snprintf`, division, full-table walks or unguarded `printf`. The serial line
  takes 94 ms per KB. Bake UVs at load.
- Style: lines up to 100 characters, one statement, struct field or enum value per line, no chained ternaries,
  small named functions, named constants.
- Read `docs/plans/PERF_PLAN.md` before touching rendering, AI, collision, animation or culling. Boot
  measurements go in `docs/PERF_NOTES.md`.

## Memory

- Give the RAM, VRAM and sound memory cost in KB before writing code. If it does not fit, reuse a similar
  asset that is already loaded and record a DEPARTURE. Story and gameplay come before extras.
- After loading, a campaign map keeps at least 2 MB free and a multiplayer match at least 1 MB. No failed
  texture uploads, and VRAM stays above its reserve. Cutscenes have their own budget.
- Read these from the newest serial log. Release images log little; use the debug row SERIAL LOG = FULL.

## Review

Review a change before committing it. Check, and say what was found on: SH4ZAM and KOSMOS Maths use, copies,
alignment, the KallistiOS path, memory cost, and the OpenCE source.

A change is blocked by a crash or hang, wrong gameplay, the memory limits, an alignment error, or a broken
build or test. Fix wording, labels and comments along the way.

## F78 and F82 FROZEN

The a10 command display layers (F78) and nav wall screens (F82) are finished. Do not change these displays.
The rest of a10 is open. Shared code they use (self-illumination in `level.c`, `texanim.py`, the device
texture rows) may change only if `test_a10_displays_locked`, `test_a10_frozen_golden` and
`test_a10_bridge_isolation` show the displays are identical.

## Disc profiles

- Emulator and GDEMU images are full quality. Cuts made to fit a CD-R (33 kHz cutscene voice, fewer voices,
  lower music rate) apply only when `PLAY_MODE` is `gdrom`. Unset means full quality.
- Write each cut and the MB it saves in `docs/BUILD.md`. Memory and speed cuts apply to every mode.

## Player text

- If a video option, preset or default changes, update its menu note, the Video settings table in
  `docs/GAME_GUIDE.md`, and `docs/CONTROLS.md` together. `video_presets` and `video_apply_options` in
  `menu.c` must agree.
- A menu note is one short sentence saying what the option does: about 60 characters, 100 at most. No model,
  map or engine names. Use units a player can see (seconds, %, metres), not vertex counts.
- No visible change to the look of the game or its menus without asking.

## Tests on the Dreamcast

The console runs dcload-ip and shows its address on screen. Send with `dc-tool-ip -t <address> -x <file.elf>`,
started in the background from the folder `/pc/` maps to, with its log in the scratch folder. Run one at a
time, start a new one for each send, and wait until the console is back in dcload-ip.

Review a test before sending it: what it does to the hardware, how it ends, and what could freeze. If one
freezes the console, find the cause on the PC before sending it again.

Every test returns to dcload-ip without a reset:

1. Stop threads and sound.
2. Call `sh4der_pvrx_wait_idle`, `sh4der_pvrx_wait_hook(0)`, then `pvr_shutdown`.
3. Shut down the DMA queue.
4. Return from main.

A test with a menu needs a quit option that does the same. Results go through `printf`. Do not use
`tools/netload.py`, UDP or `sh4der_netload_start`: its network thread never stops.

Screenshots use the SH4DER-PVR network test kit (`wiki/methods/network-test-kit.md` in that repo):

- At start: `sh4der_netshot_files("/pc/<scratch>/pvr-shots/<tag>-")`. After a render: `sh4der_netshot("<name>")`.
- They arrive as `<tag>-<name>.raw` (16-bit) or `.raw32` (32-bit).
- That repo's `tools/shot565.py <files or folder>` makes PNGs, and `tools/shotstitch.py` joins four quarters
  (top left, top right, bottom left, bottom right, output).
