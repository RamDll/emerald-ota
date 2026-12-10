# emerald OTA — `test` branch

This branch is a **manual test channel** for the unofficial LineageOS 24.0 build for
POCO M6 Pro 4G / Redmi Note 13 Pro 4G (`emerald`).

It is **not** read by the LineageOS Updater: on the phone the updater is pointed at
`main` (`lineage.updater.uri=.../main/emerald/{incremental}.json`), so nothing published
here appears in the system Updater automatically.

## Current test build: 2.24.1 (vanilla)

- Full OTA and incremental ZIPs, images and tools:
  https://github.com/RamDll/emerald-ota/releases/tag/2.24.1-test
- Tester README (English): `README.txt` in that release.
- Update lists for tools that read this branch: `emerald/*.json` (URLs point to the
  release assets above).

### What is in 2.24.1

No user-visible changes compared to 2.24. The VINTF debt (B32) is closed: 15 vendor HAL
instances were added to the device framework compatibility matrix, and the standard OTA
compatibility check now passes without `--skip_compatibility_check`. The vendor partition
is still B89 byte for byte (raw EROFS `c380969c…`).

### Install

Full OTA, same signing keys as 2.24, user data preserved:

```bash
adb sideload lineage-24.0-2.24.1-emerald-signed-ota.zip
# recovery -> Apply update -> From ADB
```

The incremental ZIP applies only to a phone already running 2.24; on 2.23 use the full OTA.
Rollback to 2.23 requires a clean install (stock 305 -> sideload 2.23).

## Publishing a new test build

Keep `main` untouched (phones must not see the test build). Push the generated
`emerald/*.json` to this branch, create a release with a `-test` tag, upload the assets,
and use that tag in `--files-url` when generating the JSON.
