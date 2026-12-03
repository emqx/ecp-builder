# ECP builder

This repository contains the ECP builder used for building ECP package and container images.


## Requirements

1. ECP backend & frontend repositories must have the same tag.
2. Create a same tag to this repository to trigger the build.


## package & container image

1. saved as `ghcr.io/emqxecp/[container-image-name]:<tag>`
2. available at [GitHub Container Registry](https://github.com/orgs/emqxecp/packages)
3. install package available at releases [GitHub Releases](https://github.com/emqx/ecp-builder/releases)

## Export images as tar files

Release assets only contain the installer packages, **not** the container images. To collect every image required by a release for a single architecture (including dependencies such as PostgreSQL and Redis) and export them as `tar.gz` files:

### Prerequisites

- Linux host (the bundled `emqx_ecp_ctl` relies on GNU `readlink -f`)
- Docker with the Compose v2 plugin
- `envsubst` (`apt install gettext` on Debian/Ubuntu)
- `gh` CLI — optional, only used to download the installer package
- GHCR credentials with package read permission

```bash
export TAG=1.2.3        # release tag
export ARCH=amd64       # amd64 or arm64
export GHCR_USER=...
export GHCR_TOKEN=...
```

### Step 1: download the installer package

```bash
INSTALLER="emqx-ecp-${ARCH}-docker-compose-installer-${TAG}.tar.gz"
gh release download "$TAG" --repo emqx/ecp-builder --pattern "$INSTALLER" --dir .
```

If `gh` is not available, download the same file manually from the
[releases page](https://github.com/emqx/ecp-builder/releases) and place it in the
current directory.

### Step 2: run the export script

Save the following as `export-ecp-images.sh` and run it (`bash export-ecp-images.sh`).
It extracts the installer, asks `emqx_ecp_ctl` for the exact image list of this
release, pulls each image for the requested platform and saves one `tar.gz` per
image. The image list is authoritative: it is rendered from the same
`docker-compose.yaml` the installer uses.

```bash
#!/usr/bin/env bash
set -euo pipefail

# ============ parameters ============
TAG="${TAG:-1.2.3}"                          # release tag
ARCH="${ARCH:-amd64}"                        # amd64 | arm64
PLATFORM="linux/${ARCH}"
USE_GHCR_MIRROR="${USE_GHCR_MIRROR:-0}"      # 1 = pull dependencies from ghcr.io/emqxecp as well
REPO="emqx/ecp-builder"
OUT_DIR="$(pwd)/ecp-images-${TAG}-${ARCH}"
WORK_DIR="$(pwd)/ecp-installer-${TAG}-${ARCH}"
INSTALLER="emqx-ecp-${ARCH}-docker-compose-installer-${TAG}.tar.gz"

: "${GHCR_USER:?please export GHCR_USER}"
: "${GHCR_TOKEN:?please export GHCR_TOKEN}"

command -v docker >/dev/null || { echo "docker not found" >&2; exit 1; }
docker compose version >/dev/null 2>&1 || { echo "docker compose not found" >&2; exit 1; }

echo "==> docker login ghcr.io"
echo "$GHCR_TOKEN" | docker login ghcr.io -u "$GHCR_USER" --password-stdin

echo "==> download installer: $INSTALLER"
if [[ ! -f "$INSTALLER" ]]; then
  gh release download "$TAG" --repo "$REPO" --pattern "$INSTALLER" --dir .
fi

echo "==> extract installer"
mkdir -p "$WORK_DIR"
tar xzf "$INSTALLER" -C "$WORK_DIR"
COMPOSE_DIR="$WORK_DIR/docker-compose"
cd "$COMPOSE_DIR"

echo "==> generate image list"
printf '%s\n' "$TAG" "" "" \
  | ./emqx_ecp_ctl configure --show-images 2>/dev/null \
  | grep -E '^[^[:space:]]+:[^[:space:]]+$' \
  | sort -u > "$WORK_DIR/images.txt"

if [[ ! -s "$WORK_DIR/images.txt" ]]; then
  echo "image list is empty, check $COMPOSE_DIR" >&2
  exit 1
fi

echo "==> images to export ($(wc -l < "$WORK_DIR/images.txt" | tr -d ' ')):"
cat "$WORK_DIR/images.txt"

mkdir -p "$OUT_DIR"
while IFS= read -r img; do
  [[ -z "$img" ]] && continue

  name="${img%%:*}"
  tag="${img##*:}"
  basename="${name##*/}"
  mirror="ghcr.io/emqxecp/${basename}:${tag}"

  pull_ref="$img"
  [[ "$USE_GHCR_MIRROR" == "1" ]] && pull_ref="$mirror"

  echo "==> [$PLATFORM] pull $pull_ref"
  if ! docker pull --platform "$PLATFORM" "$pull_ref"; then
    if [[ "$pull_ref" != "$mirror" ]]; then
      echo "    !! pull failed, fallback to GHCR mirror: $mirror"
      docker pull --platform "$PLATFORM" "$mirror"
      docker tag "$mirror" "$img"
    else
      echo "    !! pull failed: $img" >&2
      exit 1
    fi
  elif [[ "$pull_ref" != "$img" ]]; then
    docker tag "$pull_ref" "$img"
  fi

  fname="$(echo "$img" | tr '/:' '__').tar.gz"
  echo "    save -> $OUT_DIR/$fname"
  docker save "$img" | gzip > "$OUT_DIR/$fname"
done < "$WORK_DIR/images.txt"

echo "==> done: $OUT_DIR"
ls -lh "$OUT_DIR"
```

Set `USE_GHCR_MIRROR=1` when the host cannot reach Docker Hub or other upstream
registries. CI mirrors dependency images to
`ghcr.io/emqxecp/<image-name>:<upstream-tag>` (the upstream tag, not the release
tag); with this flag the script pulls from there and re-tags each image back to
the name expected by `docker-compose.yaml` before saving. A failed upstream pull
also falls back to the GHCR mirror automatically.

### Step 3: verify and transfer

```bash
for f in ecp-images-${TAG}-${ARCH}/*.tar.gz; do
  gzip -t "$f" && echo "OK  $f"
done
du -sh ecp-images-${TAG}-${ARCH}
```

Copy both `ecp-images-${TAG}-${ARCH}/` and the installer `.tar.gz` to the
offline host.

### Step 4: load on the target host

```bash
tar xzf emqx-ecp-${ARCH}-docker-compose-installer-${TAG}.tar.gz
cd docker-compose

for f in /path/to/ecp-images-${TAG}-${ARCH}/*.tar.gz; do
  echo "loading $f"
  gunzip -c "$f" | docker load
done

./emqx_ecp_ctl configure      # use the same tag and the default ghcr.io registry
./emqx_ecp_ctl start --offline
```

### Notes

- `gh` is only needed to download the installer; if the installer file already
  exists in the working directory, the script runs without `gh`.
- Images are multi-arch manifests. Use the exact release tag (e.g. `1.2.3`), not
  `latest`: `ecp-ai` and `ecp-emqx-agent*` are only published under the exact tag.
- Export each architecture separately (`ARCH=amd64` / `ARCH=arm64`).
- If telegraf is enabled during installation, make sure its image is in the
  generated list; otherwise pull it for the same architecture manually.


