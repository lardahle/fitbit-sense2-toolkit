# fitbit-sense2-toolkit

Tooling and hard-won notes for **sideloading your own apps and clock faces onto a Fitbit
Sense 2 (and Versa 4) from Linux**, after Google's 2026 lockdown — plus pulling your own
biometric data out, without the Google Health app.

The Sense 2 / Versa 4 are **not** officially SDK-supported, and Google removed third-party
Gallery installs in Nov 2026. But the USB developer bridge still works, so you can build,
install, and debug your own watch code. This repo collects everything needed to do that on
Linux, discovered the hard way.

> Unofficial, educational, use at your own risk. Nothing here touches the signed firmware —
> it is app/clock-face sideloading on stock firmware, not a jailbreak.

## What's here
- **`SIDELOADING.md`** — the full method, start to finish: the stuck-pogo-pin gotcha, the Linux
  udev rule, the SDK-CLI patches, build targets, and the `connect device` → `install` flow.
- **`51-fitbit.rules`** — udev rule granting your user access to the watch's USB interface.
- **`patches/`** + **`PATCHES.md`** — the four `@fitbit/sdk-cli` patches that make device-only,
  Google-account-free USB installs work (login bypass, relay-403 tolerance, device-only install,
  crash-hardened debugger), with what/why/how-to-apply for each.
- **`tools/fitbit_sleep.js`** — mint a Fitbit API token for a Google-migrated account (via the
  first-party Google handoff) and pull stage-level sleep data. Generalizes to any `/1/user/-/…`
  biometric endpoint.

## The short version
1. Confirm the charging cable's pogo pins are all springy (a stuck **data** pin = charges but no
   USB — this cost hours).
2. `sudo cp 51-fitbit.rules /etc/udev/rules.d/ && sudo udevadm control --reload-rules && sudo udevadm trigger`, reseat the watch.
3. In a Fitbit SDK project, set build targets to `hera` (Versa 4) / `rhea` (Sense 2) via
   cmengler's `@fitbit/sdk-build-targets`, `npm install`, then apply the CLI patches (`PATCHES.md`).
4. `export FITBIT_QA_COMMANDS=1 && npx fitbit` → `connect device` → `install`.

## What does NOT work (so you don't chase it)
- **Phone companion / Developer Relay:** needs a Google-authorized OAuth client; the Google
  sign-in 403s it. So installs are **device-only** (no companion, settings must live on-watch).
- **Gallery private links:** the Google Health app won't open them ("content not available").
- **Old Fitbit app APK:** support ended 2026-07-15; it can't re-enable the relay.
- **Custom firmware:** Sense 2 is an Ambiq Apollo4 with signed secure boot — no public break.
- **Standard BLE heart-rate broadcast:** Sense 2 doesn't have it (Charge 6 / Pixel Watch do);
  the SDK exposes no raw BLE. Data out is watch→companion (blocked) or batch over USB.

## Credits & sources
This toolkit stands on prior unofficial work — cite it if you build on this:
- **[cmengler/fitbit-app-versa4](https://github.com/cmengler/fitbit-app-versa4)** — the original
  unofficial Versa 4 / Sense 2 sideload approach and the `@fitbit/sdk-build-targets` fork that
  adds the `hera` / `rhea` build targets. The core of the install path here.
- **[yeohongred/fitbit-versa4-sense2-sdk](https://github.com/yeohongred/fitbit-versa4-sense2-sdk)**
  — unofficial SDK dev guide for the Versa 4 / Sense 2 (SDK version pins, target codenames,
  gam.fitbit.com developer setup).
- **[raitoxlol/fitbit-cli PR #3](https://github.com/raitoxlol/fitbit-cli/pull/3)** — the
  first-party Google-handoff OAuth flow (`fitbit.google.com/auth/signin` → `web-api.fitbit.com`,
  client `228TQF`) that `tools/fitbit_sleep.js` uses to get a token for a Google-migrated account.
- Official Fitbit SDK (`@fitbit/sdk`, `@fitbit/sdk-cli`) — the patches here are local
  modifications to the CLI, not a fork of it.
