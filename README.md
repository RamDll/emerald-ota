# emerald OTA — `test` branch

This branch is a **manual test channel** for the unofficial LineageOS 24.0 build for
POCO M6 Pro 4G / Redmi Note 13 Pro 4G (`emerald`).

It is **not** read by the LineageOS Updater: on the phone the updater is pointed at
`main` (`lineage.updater.uri=.../main/emerald/{incremental}.json`), so nothing published
here appears in the system Updater automatically.

## Current test build: 2.25.1 (GApps)

- Full OTA and incremental ZIPs, images and tools:
  https://github.com/RamDll/emerald-ota/releases/tag/2.25.1-test
- Tester README (English): `README.txt` in that release.
- Update lists for tools that read this branch: `emerald/*.json` (URLs point to the
  release assets above).
- Build id: `1797052542` (2.25.1-userdebug, security patch 2026-12-01, slot `_a` on the
  phone after `adb sideload`, 2.25 keeps running in slot `_b`).

### What is in 2.25.1

- **Bugreport and "Developer options" are fixed.** The vendor dumpstate HAL runs again
  with its own SELinux label and domain (`hal_dumpstate_impl`), as on stock 305. On 2.25 a
  full `bugreportz` never finished and "Developer options" opened a black screen with an
  ANR (B102).
- **"Charging control"** appears in Settings → Battery (LineageOS charging control via
  `battery/input_suspend`). Control engages by itself only above 80% charge — that is the
  design of the Toggle provider, below 80% the switch changes nothing (B103).
- **`collide_detect` (handle 0x4b, 100 Hz) is off**: Xiaomi's "fall recorder" no longer
  polls the sensor in idle (B103). The after-sales fall log is not written; touch
  rejection, auto-brightness and FOD are unaffected.
- GApps (MindTheGapps) live in `/product`, same as on 2.25.

### Install

Full OTA, same signing keys as 2.24/2.25, user data preserved:

```bash
adb sideload lineage-24.0-2.25.1-emerald-signed-ota.zip
# recovery -> Apply update -> From ADB
```

The incremental ZIP applies only to a phone already running 2.25; from 2.24.1 or older use
the full OTA. Coming from the vanilla 2.24.1, a clean install may be needed if Play
services misbehave after the update (GApps are part of the ROM now).

Rollback: `fastboot set_active b` returns to 2.25 without losing data; alternative is a
clean install from stock 305.

## Publishing a new test build

Keep `main` untouched (phones must not see the test build). Build staging for the test tag
(`make_ota_json.py --files-url .../releases/download/<N>-test`), then publish with
`OTA_BRANCH=test`:

```bash
OTA_BRANCH=test scripts/ota-server/publish_github.sh <staging> <N>-test "<notes>" <tester dir>
```

The script uploads the assets, creates the `-test` release on this branch and pushes
`emerald/*.json` here only; `main` is neither pushed nor changed in that mode.
