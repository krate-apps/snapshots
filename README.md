# Snapshots

This tree publishes **snapshot releases** tagged `snapshot-<id>` (for example `snapshot-20260510`). Each release ships one machine-readable **`BINARIES_CATALOG.json`** plus the referenced `.deb` files, with stable GitHub `browser_download_url` links for **zenfw** (`signing_purpose::binaries`, embedded key id `binaries_catalog`).

## Signing (CI)

- **GitHub Actions secret:** `KRATE_MANIFEST_KEY_BINARIES` — RSA-4096 PKCS#8 PEM (same key pair as `console/zenfw/keys/binaries.pub.pem` / embedded `binaries_catalog`).

Local signing uses the same canonical JSON + `openssl dgst -sha256 -sign` path as `tools/ci/catalog/sign_app.py` for applications (see `tools/ci/catalog/catalog_crypto.py`).

## Downstream / release packaging

- **zenfw** loads `/var/lib/krate/binary/BINARIES_CATALOG.json` (or `KRATE_BINARY_CATALOG_PATH`) and verifies the signature before trusting `deb_url` / checksums.
- **Release packaging** ([`krate-tools/scripts`](https://github.com/krate-tools/scripts) `tools/deb/build-deb.sh`): set `KRATE_BINARIES_SNAPSHOT_TAG=snapshot-…` to bundle a catalog into the `.deb` at build time; catalog fetch/verify uses the public GitHub API and `console/zenfw/keys/binaries.pub.pem`.

## CI layout

The GitHub workflow in `.github/workflows/snapshot.yml` checks out **[krate-apps/tools](https://github.com/krate-apps/tools)** (read-only) to run `ci/catalog/binary.py`, then publishes assets on **this** snapshots repository.

## What it is for

Downstream tooling (Zen) reads **`BINARIES_CATALOG.json`** to know which `.deb` to download for each app family (Deluge, qBittorrent, rTorrent, Transmission, etc.), including checksums and install paths. Mirroring the `.deb` files on the publishing repo keeps `deb_url` values stable even when upstream build repos change.

Each slot records `channel`: `stable` for a normal GitHub release, `beta` for a pre-release. HarmonyUI and `zen software add -B` can install any unlocked slot. To make a reported-buggy version uninstallable, add its `family` and `slot` to `locks.json` next to the catalog builder and republish the snapshot. The signed catalog then carries `"locked": true` (and an optional `lock_reason`); zen refuses a new download or select of that slot.
