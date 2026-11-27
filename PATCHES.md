# SDK-CLI patches for device-only, Google-account-free USB installs

Four local edits to `@fitbit/sdk-cli` (and its `fdb-debugger`) that make USB sideloading work
on a Google-migrated account with no phone companion. They live in `node_modules`, so **re-apply
after every `npm install`**. Paths are relative to your project's
`node_modules/@fitbit/…/lib/`. The full patched copies of the first three are in `patches/`;
all four are described below so you can re-derive them against a different CLI version.

Verified against `@fitbit/sdk-cli` `~1.8.0-pre.10`.

## 1. `sdk-cli/lib/cli.js` — skip the cloud login
**Why:** the CLI logs in before opening its shell; for a Google account the browser auth 403s,
and the loopback server (`127.0.0.1:13579`) then hangs forever waiting for a code that never
comes. A USB install needs no cloud login at all.
**Change:** in `main()`, replace the `await checkLogin()` / `userProfile()` block with a no-op:
```js
// [patch] USB-only offline install: skip cloud login (Google-account 403 hangs the loopback)
console.log('(USB/offline mode: cloud login skipped)');
```

## 2. `sdk-cli/lib/models/HostConnections.js` — tolerate the Developer Relay 403
**Why:** `listOfType()` queries the cloud Developer Relay **first** and **throws** on failure,
before it ever enumerates USB — so the relay 403 blocks USB device listing too.
**Change:** in `listOfType()`, swallow the relay error instead of throwing:
```js
catch (error) {
    // [patch] tolerate Developer Relay failure (Google-account 403) so USB hosts still list
}
```

## 3. `sdk-cli/lib/commands/install.js` — device-only fallback when no phone
**Why:** if an app has a companion and no phone connects, install aborts the **whole** thing,
including the device component. We can't install a companion (needs the relay), but we still
want the device part.
**Change:** make `const hasCompanion` a `let`, and when the phone connect fails, skip the
companion instead of returning:
```js
if (!result) {
    // [patch] no phone (relay 403): install device component only, skip companion
    cli.activeCommand.log('No phone available — installing device component only.');
    hasCompanion = false;
}
```

## 4. `fdb-debugger/lib/index.js` — crash-hardened console stream
**Why:** `convertTimestamp()` reads `this.epoch.getTime()`, but a device log message can arrive
before the epoch handshake sets `this.epoch`, throwing `Cannot read properties of undefined` and
killing the debug session — fatal for capturing a long overnight log dump.
**Change:** make it null-safe:
```js
convertTimestamp(relativeTS) {
    // [patch] tolerate messages that arrive before the epoch handshake
    const base = this.epoch ? this.epoch.getTime() : Date.now();
    return new Date(base + relativeTS * 1000);
}
```

## Applying
```sh
# with your project's node_modules installed:
CLI=node_modules/@fitbit/sdk-cli/lib
cp patches/cli.js             "$CLI/cli.js"
cp patches/HostConnections.js "$CLI/models/HostConnections.js"
cp patches/install.js         "$CLI/commands/install.js"
# patch 4 is edited in place (no full copy shipped) — see above:
sed -i 's/return new Date(this.epoch.getTime() + relativeTS \* 1000);/const base = this.epoch ? this.epoch.getTime() : Date.now(); return new Date(base + relativeTS * 1000);/' \
  node_modules/@fitbit/fdb-debugger/lib/index.js
```
The shipped `patches/*.js` match the pre-release CLI above; on a different version, apply the
described edits by hand rather than overwriting.
