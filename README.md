# Snapshots

This tree publishes **snapshot releases** tagged `snapshot-<id>` (for example `snapshot-20260510`). Each release ships one machine-readable **`BINARIES_CATALOG.json`** plus the referenced `.deb` files, with stable GitHub `browser_download_url` links for **zenfw** (`signing_purpose::binaries`, embedded key id `binaries_catalog`).

## Signing (CI)

- **Preferred GitHub Actions secret:** `BINARIES_CATALOG_SIGNING_PRIVATE_KEY` — RSA-4096 PKCS#8 PEM (same key pair as `console/zenfw/keys/binaries.pub.pem` committed in the main repo).
- **Legacy:** `CATALOG_SIGNING_PRIVATE_KEY` is still read by `tools/ci/catalog/binary.py` if the preferred secret is unset (migration window).

Local signing uses the same canonical JSON + `openssl dgst -sha256 -sign` path as `tools/ci/catalog/sign_app.py` for applications (see `tools/ci/catalog/catalog_crypto.py`).

## Downstream / release packaging

- **zenfw** loads `/var/lib/krate/binary/BINARIES_CATALOG.json` (or `KRATE_BINARY_CATALOG_PATH`) and verifies the signature before trusting `deb_url` / checksums.
- **Main repo** `used-tools/deb/build-deb.sh` (or wrapper `releases/scripts/build-deb.sh`): set `KRATE_BINARIES_SNAPSHOT_TAG=snapshot-…` to bundle a catalog into the `.deb` at build time; catalog fetch/verify uses the public GitHub API and `console/zenfw/keys/binaries.pub.pem`.

## CI layout

The GitHub workflow in `.github/workflows/snapshot.yml` checks out **[krate-binaries/tools](https://github.com/krate-binaries/tools)** (read-only) to run `ci/catalog/binary.py`, then publishes assets on **this** snapshots repository.

## What it is for

Downstream tooling (Zen) reads **`BINARIES_CATALOG.json`** to know which `.deb` to download for each app family (Deluge, qBittorrent, rTorrent, Transmission, etc.), including checksums and install paths. Mirroring the `.deb` files on the publishing repo keeps `deb_url` values stable even when upstream build repos change.
