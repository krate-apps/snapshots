# MediaEase binaries — automated snapshot catalog

This repo publishes **snapshot releases** (`snapshot-<id>`) containing:

- **`BINARIES_CATALOG.json`** — consumed by Zen (`zenfw` binary module)
- **Mirrored `.deb` files** — stable URLs on this repo (`deb_url` points here)

There is **no `snapshot.yaml`**. The script **`scripts/build_catalog.py`** walks **GitHub Releases** on upstream repos (see `DEFAULT_RULES` in that file), finds matching `.deb` assets, downloads them, computes SHA-256, infers **`install_base`** from the package tree (`dpkg-deb -x` → `/opt/MediaEase/vendor/...`), and emits the catalog.

### What is scanned by default

| Upstream repo | Family id | Notes |
|----------------|-----------|--------|
| `MediaEase-binaries/boost-builds` | `boost` | `libboost-all-dev_*_amd64.deb` |
| `MediaEase-binaries/deluge-builds` | `deluge` | |
| `MediaEase-binaries/qBittorrent-builds` | `qbittorrent-nox` | Several `.deb` per qBittorrent release tag |
| `MediaEase-binaries/rtorrent-builds` | `rtorrent` | Embeds dumptorrent/mktorrent from upstream `.deb`; no separate snapshot rows |
| `MediaEase-binaries/transmission-builds` | `transmission-daemon` | |

### Deliberately **not** scanned

- **`rasterbar-builds`** — libtorrent-rasterbar is not chosen standalone in this flow; it is pulled in by stacks that need it.
- **`xmlrpc-c-builds`** — legacy path (old rtorrent without tinyxml2); current builds use tinyxml2.
- **Standalone `mktorrent` / `dumptorrent` repos** — those tools are **already unpacked into the rtorrent vendor tree** in `tools/packages/rtorrent/build.sh`, so separate catalog entries would duplicate payloads.

### Optional overlay

To point at forks or tweak globs, add **`catalog_sources.yaml`** at the repo root (see `scripts/catalog_sources.example.yaml`) and pass **`--sources`** — the workflow applies it automatically if that file exists.

### Publish (CI)

**Actions → Publish snapshot** → enter **`snapshot_id`** (e.g. `20260510`). Tag becomes **`snapshot-20260510`**.

Requires **`GH_TOKEN`/`GITHUB_TOKEN`** so `gh api` / `gh release download` can read org repos.

### Local dry-run

```bash
export GH_TOKEN=…   # or gh auth login
export SNAPSHOT_TAG=snapshot-test
export SNAPSHOT_ID=test
python3 scripts/build_catalog.py --snapshot-tag "$SNAPSHOT_TAG" --snapshot-id "$SNAPSHOT_ID" --out /tmp/BINARIES_CATALOG.json
```

Add **`--copy-debs-to dist`** to mirror files like CI.
