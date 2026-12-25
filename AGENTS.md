# AGENTS.md — zmk-new_corne

Reference for any agent (or future-me) landing in this repo. Read this before
touching branches, the keymap, or syncing upstream.

## What this repo is

A **ZMK user-config repo** (not a full ZMK firmware fork) for a custom "eyelash"
Corne keyboard. Ships only personalization: `config/` (keymap + conf),
`keymap-drawer/` renders, `.github/workflows/` (build + draw CI), `boards/shields/`
board def inherited from upstream. The ZMK firmware itself is pulled by CI via
`config/west.yml`, not stored here.

### Fork chain (GitHub)
```
tokyo2006/zmk-config-corne        ← original template
  └─ a741725193/zmk-new_corne     ← popular "parent" fork (133★) == OUR UPSTREAM
       └─ YacineSahli/zmk-new_corne ← origin (this repo, personal fork)
```

## Remotes & branches

- **`origin`** → `git@github.com:YacineSahli/zmk-new_corne.git` (this fork).
- **`upstream`** → `https://github.com/a741725193/zmk-new_corne.git` (parent fork; source of upstream changes).

Canonical state (snapshot; **commit SHAs mutate on every resync** — trust the
structure, not the hashes):

| Ref | SHA | Meaning |
|-----|-----|---------|
| `main` / `origin/main` | `e5dd2a7` | upstream (1efb660) + personalization + patch, synced 2026-12-25 (AGENTS.md commit on top). NOTE: the `draw.yml` CI auto-commits `[Draw]` render regenerations on push, so `main` gains small render-only commits automatically. |
| `upstream/main` | `1efb660` | clean parent fork (the upstream base) |
| `backup/personal-before-upstream-sync-20261225` | `c82293b` | frozen **pre-sync** main (upstream 904bf0d lineage), local **and on origin** |

The old `backup/personal-before-upstream-sync` (`126ec7d`, slim lineage) and the
stray refs `a741725193-main` / `a741725193/main` are **not present** in this
checkout or on origin (checked 2026-12-25) — the dated backup above is the one
to rely on.

## The personalization contract

`main` = **upstream/main** + my customization applied on top. My customization
lives in **exactly 3 firmware files**:

- `config/eyelash_corne.keymap` — my layout
- `keymap-drawer/eyelash_corne.svg`, `keymap-drawer/eyelash_corne.yaml` — renders

The old "delete `boards/arm/eyelash_corne/`" customization is a **no-op** vs
upstream: upstream already migrated the board def to `boards/shields/eyelash_corne/`.
Do not try to delete board dirs.

### Keymap merge policy (load-bearing — do not silently change)

When re-applying my keymap onto upstream, the merge is **my layout + upstream's
encoder (#36)**, specifically:

- **Keep mine verbatim:** `default_layer` / `Number` / `Symbol` / `FN` layers and
  all key assignments, `td0` tap-dance, custom `lt: layer_tap` behavior, mouse-accel
  tuning (`&mmv_input_listener`, `&msc_input_listener`, `&msc{}`, `&mmv{}` with
  `zip_xy_scaler` / `zip_scroll_scaler`).
- **Add from upstream (#36):** `#include <behaviors/runtime-sensor-rotate.dtsi>`
  and the `rsr_vol` / `rsr_trans` behavior definitions; set every layer's
  `sensor-bindings = <&rsr_vol &rsr_trans>;`.
- **Remove (replaced by #36):** my old `rgb_encoder`, `scroll_encoder`, and
  `inc_dec_kp` sensor bindings.
- **Intentionally NOT added:** upstream's soft-off **keymap** combo (`&soft_off`
  on key-positions 1 15 29). Soft-off is still enabled *passively* via upstream's
  `config/eyelash_corne.conf` (`CONFIG_ZMK_SLEEP=y`, `CONFIG_ZMK_PM_SOFT_OFF=y`).
  Add the combo only if explicitly asked.
- **Upstream 2026-12 additions (`studio_adv`, `deb_dec`, `deb_inc`):** keep
  upstream's `#include <behaviors/runtime_macro.dtsi>` / `runtime_tapdance.dtsi`
  and the three behavior definitions (their C modules under `src/` compile from
  the devicetree). **Bound since 2026-12-25 at the owner's request**, Number layer
  (hold Space): Esc position `&studio_adv`, Y `&deb_inc`, N `&deb_dec`.
- **Dangerous actions never sit on modifier positions** (owner accidentally
  unpairs Bluetooth while typing, 2026-12-25): with `lt` at 200 ms, a held
  Space/Backspace/Enter rolls into the layer and the next Shift/Ctrl press fires
  whatever sits there. `&bt BT_CLR` → Number layer Tab position (left of BT_SEL
  0–4), `&bt BT_CLR_ALL` → Number layer right outer thumb, `&out OUT_USB` /
  `OUT_BLE` → FN layer T / G positions. Keep Shift/Ctrl/Alt/Gui/Tab/Esc
  positions `&trans` on the thumb-held layers.

## Sync procedure (re-apply customization on a new upstream)

The reusable overlay is `patches/personal-customizations.patch` (diff of the 3
firmware files vs `upstream/main`; scoped so it never includes itself).

```
git fetch upstream
git checkout main
git reset --hard upstream/main
mkdir -p patches                                   # not in upstream; reset removes it
git checkout <backup-branch> -- AGENTS.md          # same: not in upstream
git apply --3way patches/personal-customizations.patch   # keymap hunk conflicts if upstream edited the layers
git commit -am "Re-apply personal customization"
git push --force-with-lease origin main
```

`--force-with-lease` is correct here: `main` is rebased onto upstream, so it
diverges from `origin/main` every sync. The backup branch + GitHub server reflog
preserve prior history.

To regenerate the patch after editing the keymap:
```
git diff upstream/main -- config/eyelash_corne.keymap \
    keymap-drawer/eyelash_corne.svg keymap-drawer/eyelash_corne.yaml \
    > patches/personal-customizations.patch
```

## Build & verify notes

- **Build deps:** keymap uses `&mmv`/`&msc`/`&mkp` (pointing/mouse) → requires
  `CONFIG_ZMK_POINTING=y` (+ `CONFIG_ZMK_POINTING_SMOOTH_SCROLLING=y`), which
  upstream's `config/eyelash_corne.conf` provides. Do not drop these conf flags.
- **No local ZMK build:** this environment has no `west`/Zephyr SDK. The
  `.github/workflows/build.yml` CI is the real compiler check — watch it after push.
  Since upstream 2026-12 it reuses `cormoran/zmk/.github/workflows/build-user-config.yml@main+dya`,
  and `config/west.yml` pins `cormoran/zmk@main+dya` + Zephyr
  `v4.1.0+zmk-fixes+nrf-half-duplex-uart` (the "ZMK 4.1 DYA" line) — a different
  firmware generation from the pre-2026-12 `v0.3.0` build.
- **Upstream conf facts (not customized here, they come with the sync):** kscan
  debounce default is now **3 ms** (was 8 ms; raise it or bind `&deb_*` if keys
  chatter) and `CONFIG_WS2812_STRIP=y` was dropped (driver is selected from the
  devicetree now).
- **Renders:** `keymap-drawer` is not installed locally; `.github/workflows/draw.yml`
  regenerates `keymap-drawer/*` on push. Committed renders are my layout (close
  match); CI refreshes them precisely.
- Keymap sanity checks after edits: old encoder refs (`rgb_encoder` /
  `scroll_encoder` / `inc_dec_kp`) must be 0; braces balanced; all 4 layers carry
  `<&rsr_vol &rsr_trans>`.

## Firmware build & flashing

The keyboard is a Corne ("eyelash") on **nice!nano v2** controllers with
**nice_view** OLED displays. Firmware is built by CI, not locally (no
`west`/Zephyr SDK in this environment).

**CI:** `.github/workflows/build.yml` reuses
`cormoran/zmk/.github/workflows/build-user-config.yml@main+dya`. Triggers on
push (path-filter ignores `keymap-drawer/**`) and `workflow_dispatch`. Matrix
(`build.yaml`, board id `nice_nano//zmk` = nice!nano v2):

- `nice_nano_v2` + `eyelash_corne_right nice_view`
- `nice_nano_v2` + `eyelash_corne_left nice_view` — studio-rpc-usb-uart snippet;
  artifact named `eyelash_corne_studio_left` (enables live ZMK Studio editing)
- `nice_nano_v2` + `settings_reset`

A green run uploads a single **`firmware`** artifact = zip of `.uf2` files.
Downloads require a GitHub login; artifacts expire (~90 days).

**To flash after a build/sync:**

1. Download the `firmware` artifact from the latest **green** run (Actions tab).
2. Unzip → `.uf2` files (left / right / studio_left / settings_reset).
3. **Flash `settings_reset` to BOTH halves first** — clears stored settings,
   **mandatory after the 2026-12 sync** (Zephyr 4.1 / ZMK `main+dya` jump;
   upstream's README says reset-first). Double-tap reset → a USB drive
   mounts → drag the `.uf2` onto it → it auto-reboots.
4. Flash each half: double-tap reset → drag the matching `…_left` / `…_right`
   `.uf2` onto the drive. Use the `…_studio_left` variant for the left only if
   you want ZMK Studio over USB.
5. Verify: encoder uses runtime-sensor-rotate (#36); personal layout intact.

If a build goes red, the Actions log shows the devicetree error; fix, push,
re-download.

## Pitfalls — DO NOT

- **Do not linear-rebase `main` onto `upstream` commit-by-commit.** The two
  histories are structurally divergent (slim config lineage vs full-board lineage)
  and conflict on nearly every commit. Use the reset + patch procedure above.
- Do not delete `boards/shields/eyelash_corne/` — that's upstream's current board
  def and is required to build.
- Do not "bring back" `boards/arm/eyelash_corne/` — it's the deprecated location.
- Do not force-push without `--force-with-lease`, and never overwrite a
  `backup/*` branch.

## Artifacts

- `patches/personal-customizations.patch` — the personalization overlay (committed).
- `backup/personal-before-upstream-sync-20261225` — frozen pre-sync main (`c82293b`, on origin).
- This file, `AGENTS.md` — orientation.

## Current state (as of 2026-12-25)

- `main` synced to upstream `a741725193/zmk-new_corne` (`1efb660`) + personalization,
  commit `e5dd2a7`; CI green on both workflows (Build ZMK firmware run
  `51852414969`, `firmware` artifact expires 2027-03-25; Draw found nothing to
  re-render).
- Keymap = my layout (verbatim) + upstream runtime-sensor-rotate encoder (#36)
  + upstream's 2026-12 includes and `studio_adv`/`deb_dec`/`deb_inc` definitions,
  bound on the Number layer; BT-clear/output keys moved off Shift positions.
  Soft-off keymap combo intentionally omitted (passive conf soft-off retained).
- **Not yet flashed/verified by owner** (the 2026-08-08 sync was).
- `upstream` remote configured; `patches/personal-customizations.patch` reusable
  for future syncs (see "Sync procedure").
