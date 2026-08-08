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
| `main` / `origin/main` | `c7537ba` | upstream + personalization + patch artifact |
| `upstream/main` | `904bf0d` | clean parent fork (the upstream base) |
| `backup/personal-before-upstream-sync` | `126ec7d` | frozen copy of my **pre-sync** main (slim, board-def-removed lineage) |

Stray local refs `a741725193-main` and `a741725193/main` are leftover GitHub
web-edit refs (== `126ec7d` and `904bf0d` respectively). Safe to delete.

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

## Sync procedure (re-apply customization on a new upstream)

The reusable overlay is `patches/personal-customizations.patch` (diff of the 3
firmware files vs `upstream/main`; scoped so it never includes itself).

```
git fetch upstream
git checkout main
git reset --hard upstream/main
git apply patches/personal-customizations.patch     # add --3way if upstream drifted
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
- **Renders:** `keymap-drawer` is not installed locally; `.github/workflows/draw.yml`
  regenerates `keymap-drawer/*` on push. Committed renders are my layout (close
  match); CI refreshes them precisely.
- Keymap sanity checks after edits: old encoder refs (`rgb_encoder` /
  `scroll_encoder` / `inc_dec_kp`) must be 0; braces balanced; all 4 layers carry
  `<&rsr_vol &rsr_trans>`.

## Pitfalls — DO NOT

- **Do not linear-rebase `main` onto `upstream` commit-by-commit.** The two
  histories are structurally divergent (slim config lineage vs full-board lineage)
  and conflict on nearly every commit. Use the reset + patch procedure above.
- Do not delete `boards/shields/eyelash_corne/` — that's upstream's current board
  def and is required to build.
- Do not "bring back" `boards/arm/eyelash_corne/` — it's the deprecated location.
- Do not force-push without `--force-with-lease`, and never overwrite
  `backup/personal-before-upstream-sync`.

## Artifacts

- `patches/personal-customizations.patch` — the personalization overlay (committed).
- `backup/personal-before-upstream-sync` — frozen pre-sync main (`126ec7d`).
- This file, `AGENTS.md` — orientation.
