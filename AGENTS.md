# Agent guide

## Repository and hardware

- This is `sjhatfield/zmk-config`: **ZMK**, not QMK. A separate local `qmk_firmware` checkout is not this keyboard's configuration.
- Hardware: KeebMaker Corne 42 LP Wireless, nice!nano v2 controllers.
- Source of truth: `config/corne.keymap`, `config/corne.conf`, `build.yaml`, and `.github/workflows/build.yml`. Keep the README keymap and flashing instructions current when changing them.
- Use `gh` for GitHub queries, build status, and artifact downloads; use Git for commits and pushes.
- This personal repository does not require Jira prefixes (owner-approved exception). Use descriptive commits on a feature branch. Never force-push or stage unrelated files.
- A pushed feature branch is not automatically merged into `main`. State which branch was changed and do not imply otherwise.

## Usage and power design decisions

- Typical use: the left half (the central) stays wired to the laptop for lower latency. The right half runs on battery and is plugged in only when it runs low.
- `CONFIG_ZMK_SLEEP=n` is intentional. The owner does not want to wait for wake-up. The OLED idles off on its own.
- `CONFIG_BT_CTLR_TX_PWR_PLUS_8` was removed on branch `remove-tx-power-boost`. It was a generic tweak in the first commit, not a fix. The halves sit close to each other and the laptop. Restore it only if there are dropouts.
- The keymap has no `&out` bindings, so ZMK uses its default: USB when the host has enumerated the device, otherwise Bluetooth. ZMK always falls back to the other transport, so `&out OUT_USB` cannot force wired-only. To guarantee wired-only, forget the keyboard in macOS Bluetooth settings.
- When the Mac sleeps, it suspends USB and may cut port power. The left half then stops charging and falls back to Bluetooth.

## Power switch and USB

- Observed on the left half: it appears as `Corne_Oled_RGB` in `ioreg` only when its power switch is **off**. With the switch on, the Mac saw no USB device. The cause is unverified. Possibly the switch is wired so that the board runs from the battery and not USB.
- With the switch off, the battery may not charge. This is unverified. Check the controller charge LED in each switch position before drawing conclusions about charging.
- Before blaming the cable, try the power switch in the other position and then another cable.

## Edit, push, and build

1. Inspect the working tree and preserve any existing changes. Make the smallest keymap change and update its README documentation.
2. Run `git diff --check` and review the diff. Preview staging with `git add --dry-run <explicit-paths>`, then stage those paths and commit.
3. With the user's permission, preview the push and then push:

   ```sh
   BRANCH=$(git branch --show-current)
   git push --dry-run -u origin "$BRANCH"
   git push -u origin "$BRANCH"
   ```

4. GitHub Actions builds firmware on pushes, pull requests, and manual dispatches. Find the run for the **exact pushed commit**, not merely the latest successful run:

   ```sh
   SHA=$(git rev-parse HEAD)
   gh run list --repo sjhatfield/zmk-config --branch "$BRANCH" --commit "$SHA" \
     --limit 5 --json databaseId,headSha,status,conclusion,url
   ```

   A new run can take a few seconds to appear. Retry the query rather than pushing again.

5. Set `RUN_ID` to the matching run's ID, then wait and verify:

   ```sh
   gh run watch "$RUN_ID" --repo sjhatfield/zmk-config --exit-status
   gh run view "$RUN_ID" --repo sjhatfield/zmk-config \
     --json headSha,headBranch,status,conclusion,url
   ```

   Only download firmware from a successful matching run. On failure, inspect `gh run view "$RUN_ID" --repo sjhatfield/zmk-config --log-failed`.

## Download the firmware

Inspect the artifact list first. Use a fresh run-specific directory so older firmware cannot be mistaken for the new build. These commands assume `RUN_ID` was set above:

```sh
gh api "repos/sjhatfield/zmk-config/actions/runs/$RUN_ID/artifacts" \
  --jq '.artifacts[] | {name,expired,size_in_bytes}'
DEST="$HOME/Downloads/corne-firmware-$RUN_ID"
printf 'Download preview: firmware artifact from run %s into %s\n' "$RUN_ID" "$DEST"
test ! -e "$DEST"
```

Review the preview and ensure `test` succeeded before downloading. The artifact must be named `firmware` and not expired:

```sh
gh run download "$RUN_ID" --repo sjhatfield/zmk-config --name firmware --dir "$DEST"
ls -lh "$DEST"
```

Expected files, as configured in `build.yaml`:

| File | Purpose |
| --- | --- |
| `corne_left_oled_rgb.uf2` | Left half |
| `corne_right_oled_rgb.uf2` | Right half |
| `settings_reset.uf2` | Destructive settings reset; **not part of ordinary flashing** |

Report build completion separately from flashing completion. Downloading firmware does not change the keyboard.

## Flash on macOS

- Obtain permission before flashing and have the user identify the connected half. Both halves can expose the same `NICENANO` volume name; it does **not** identify left versus right.
- Use a **USB data cable** directly connected to the Mac. Power or lighting alone does not prove a data connection. A non-data cable previously prevented both halves from appearing; replacing it fixed the problem.
- **Never connect the halves with a TRRS cable.** They communicate wirelessly.
- **Do not flash `settings_reset.uf2`** unless the user explicitly approves a settings/pairing reset for a separate troubleshooting task.

For each half, left then right:

1. Ask the user to connect that half by USB, with its power switch **off**, and quickly press its physical reset button twice. A volume normally named `NICENANO` should appear.
2. Confirm the mounted bootloader:

   ```sh
   ls /Volumes
   ```

   Read `/Volumes/NICENANO/INFO_UF2.TXT` to verify it is a nice!nano bootloader. If the volume name differs, inspect it rather than guessing a destination.

3. Select **only the file for the user-confirmed half**. For the left half:

   ```sh
   FILE="$DEST/corne_left_oled_rgb.uf2"
   rsync --dry-run --itemize-changes "$FILE" /Volumes/NICENANO/
   ```

4. Review the dry-run output, then copy without macOS extended attributes:

   ```sh
   cp -X "$FILE" /Volumes/NICENANO/
   ```

5. The bootloader normally unmounts automatically and the keyboard reboots. Check:

   ```sh
   ls /Volumes
   /usr/sbin/ioreg -p IOUSB -w 0
   ```

   In this configuration the running USB device has appeared as `Corne_Oled_RGB`. Re-enumeration is evidence of a reboot, not proof that the intended keymap is active: verify behavior afterward.

6. Repeat for the right half, setting `FILE="$DEST/corne_right_oled_rgb.uf2"`. Reconfirm the volume and review a new dry run before copying.

Plain `cp` previously reported an extended-attribute error after the bootloader rebooted. Use `cp -X` to avoid that metadata copy. If a copy reports an error, inspect mounts and USB enumeration before retrying; do not blindly copy again or assume success.

After both halves reboot, unplug USB and turn both halves on. Existing Bluetooth pairing should normally remain intact. Test the changed key; for Right Shift, hold the outermost right pinky key immediately right of `/` and press `a` to check for `A`. ZMK Studio saved overrides may need separate attention if a successful flash does not change the active mapping; do not reset settings automatically.

## If NICENANO does not appear

Inspect the system rather than relying only on Finder:

```sh
ls /Volumes
/usr/sbin/diskutil list external
/usr/sbin/ioreg -p IOUSB -w 0
```

- If a bootloader disk exists but is not mounted, investigate its mount state.
- If the running keyboard appears but no bootloader does, check reset timing and that the physical reset button is being pressed.
- If neither the keyboard nor bootloader appears over USB, set the half's power switch to **off** first (see "Power switch and USB"). Then try a different known data-capable cable and Mac port, bypass hubs, and approve any macOS accessory prompt.
- Trying the other half on the same cable helps isolate a shared connection issue. If neither half enumerates, prioritize the cable/port before firmware or pairing resets.
