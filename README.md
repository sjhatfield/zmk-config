# ZMK Config — Corne 42 LP Wireless

Custom ZMK firmware for a [KeebMaker Corne 42 LP](https://keebmaker.com/products/corne-low-profile) wireless split keyboard with nice!nano v2 controllers.

## Keymap

### Layer 0 — Base
```
 ESC  |  Q  |  W  |  E  |  R  |  T  │  Y  |  U  |  I  |  O  |  P  | DEL
 GUI  |  A  |  S  |  D  |  F  |  G  │  H  |  J  |  K  |  L  |  ;  |  '
 SHF  |  Z  |  X  |  C  |  V  |  B  │  N  |  M  |  ,  |  .  |  /  | SHF
                CTL | LT1(Ent) | LT2(Spc) │ LT2(Bksp) | LT1(Tab) | CTL
```

Right Shift is the outermost right pinky key on the bottom letter row, immediately right of `/`.

### Layer 1 — Navigation / Arrows
```
BT_CLR|     |     |     |     |     │     | Vol↓| Vol↑|  {  |  }  | DEL
      | BT0 | BT1 | BT2 | BT3 | BT4 │  ←  |  ↓  |  ↑  |  →  |     |
RGB_T | HUE↓| HUE↑| BRI↓| BRI↑| EFF │     | PgDn| PgUp|     |     |
                ▽  |     |  ▽        │  ▽  |  ▽  |  ▽
```

### Layer 2 — Numbers / Symbols
```
  `   |  !  |  @  |  #  |  $  |  %  │  ^  |  &  |  *  |  (  |  )  | DEL
      |  1  |  2  |  3  |  4  |  5  │  6  |  7  |  8  |  9  |  0  |
      |     |     |     |  =  |  -  │     |     |     |     |  \  |
                ▽  |  ▽  |  ▽        │  ▽  |     |  ▽
```

`▽` = transparent (passthrough to base layer)

## Features

- **Quick-tap** (200ms) on all layer-tap keys — tap then hold repeats the key instead of activating the layer. Great for backspace/enter/space.
- **Bluetooth** — 5 profiles selectable from nav layer (BT0–BT4), BT_CLR in top-left corner.
- **RGB underglow** controls on nav layer bottom row.
- **ZMK Studio** support enabled for live editing via USB.

## Building

Firmware is built automatically by GitHub Actions on every push. From the [Actions tab](https://github.com/sjhatfield/zmk-config/actions), select the successful run for your branch and commit, download the **firmware** artifact, and unzip it.

See [AGENTS.md](AGENTS.md) for the CLI workflow: commit/push, verify the matching build, download artifacts with `gh`, and flash from macOS.

## Flashing

1. Connect the **left half** to your Mac with a **USB data cable**.
2. Quickly press its reset button twice. A drive normally named **NICENANO** appears.
3. Copy **`corne_left_oled_rgb.uf2`** onto that drive. It should unmount and reboot automatically.
4. Connect the **right half**, double-tap reset, and copy **`corne_right_oled_rgb.uf2`** onto its NICENANO drive.
5. Unplug USB and turn both halves on. Existing Bluetooth pairing should normally remain intact; test the changed keys.

For terminal copying on macOS, use `cp -X` to avoid extended-attribute errors when the drive automatically disconnects. See the agent guide for dry-run and verification commands.

If NICENANO does not appear, try a different **known data-capable cable** and a direct Mac USB port. A cable can power the keyboard without carrying data; this previously prevented flashing both halves.

**Do NOT flash `settings_reset.uf2` during ordinary updates** — it clears saved settings, including pairing information.

**Do NOT use a TRRS cable** with nice!nano controllers — the halves communicate over Bluetooth.
