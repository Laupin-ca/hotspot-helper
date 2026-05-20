# Hotspot Helper — distribution

This repository hosts the published Android APKs, SHA-256 sidecars, and
release notes for [Hotspot Helper](https://laupin.ca/apps/hotspot-helper/),
a Laupin app.

The source code lives in a separate repository. This one is binary
distribution only.

## Installing

The easiest path is the install walkthrough at
[laupin.ca/apps/hotspot-helper/](https://laupin.ca/apps/hotspot-helper/),
which covers the Shizuku setup and the allow-unknown-sources flow.

For a direct download, see the
[Releases page](https://github.com/Laupin-ca/hotspot-helper/releases). Each
release ships:

- `hotspot-helper-<VERSION>.apk` — the signed APK.
- `hotspot-helper-<VERSION>.apk.sha256` — the SHA-256 hash of the APK,
  also published at
  [laupin.ca/apps/hotspot-helper/latest.apk.sha256](https://laupin.ca/apps/hotspot-helper/latest.apk.sha256)
  so two independent hosts agree on what a published release contains.

## Verifying a download

```powershell
# Windows
(Get-FileHash -Algorithm SHA256 hotspot-helper-<VERSION>.apk).Hash.ToLower()
```

```bash
# macOS / Linux
shasum -a 256 hotspot-helper-<VERSION>.apk
```

The result should match the contents of the `.sha256` file shipped with the
release.

## Issues

File issues here:
[github.com/Laupin-ca/hotspot-helper/issues](https://github.com/Laupin-ca/hotspot-helper/issues).