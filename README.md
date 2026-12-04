# Custom images for Openstack

## Image definitions

[images.yaml](custom-images/images.yaml) lists every image with the OpenStack releases it is built for (`releases`) and its upstream base image (`base_image`). One image is built per (image, release) pair, so adding a release means appending it to the relevant `releases` lists. `custom-images/matrix.sh` expands the file into build rows and is used by both the local script and CI.

Kolla service images that need no change beyond the Python pin overrides and the removal of the build toolchain are built from the shared [overlay/Dockerfile](custom-images/overlay/Dockerfile): the row's `base_image` is passed as the `BASE_IMAGE` build arg and `build_args` supplies `RUN_USER` where the upstream image does not run as root.

## Python package overrides

[custom-images/overrides/](custom-images/overrides/) holds one requirements-style file per release (`2026.1.txt`, ...) with `name==version` pins that fix CVEs in third-party Python packages, one comment per pin saying why. Upstream `openstack/requirements` freezes those versions per release and does not bump them on stable branches (see the warning at the top of `upper-constraints.txt`), so a pin here is the lasting fix for that release, not a stopgap.

Every image with a Python environment runs `overrides/apply.sh` in its final stage with `uv` bind-mounted, so a pin is a one-file change and the image gains only the replaced package. A pin equal to the installed version is skipped. A pin older than what the base image ships fails the build, which is how a redundant pin gets noticed and dropped. `name>=version` is for packages the base image upgrades on its own, such as pip: a newer installed version is left alone. Only pure-Python wheels belong there; packages that need a compiler go through the `venv_builder` stage.

The `overrides` directory and the pinned `uv` image are named build contexts, declared once under `build_contexts` in `images.yaml` and passed by both `build-local.sh` and CI.

## Building images locally

Builds every listed release of every image; `PUSH_IMAGES=true` also pushes them:

```bash
bash custom-images/build-local.sh
```

The openstack-tools version is part of its `tag_template` in `images.yaml`; bump it there.

(Optional) To disable timestamps use this

```bash
export USE_TIMESTAMP="false"
```

## Building specific images or releases only

`IMAGES` takes a comma-separated list of image names, `OPENSTACK_RELEASE` a single release; both are filters, empty means all. A release filter never matches images without releases (openvswitch, sbom-discovery, snmptrapd); build those by name. For `ceph` the release is the Ceph tag, e.g. `IMAGES=ceph OPENSTACK_RELEASE=v20.2.4`.

```bash
export IMAGES="nova,neutron"
export OPENSTACK_RELEASE="2026.1"

bash custom-images/build-local.sh
```

## CI builds

[build-images.yml](.github/workflows/build-images.yml) builds and pushes to `ghcr.io/cloudification-io`:

- on push to `main`, the images whose files changed (every release of them)
- on a push that changes `images.yaml`, also the rows that are new or changed in the matrix ([changed-rows.sh](custom-images/changed-rows.sh)); all rows when the matrix before the push cannot be computed
- weekly (Monday 03:00 UTC), the rows whose `base_image` digest differs from the one recorded on the last build (label `org.opencontainers.image.base.digest`); the job summary lists the decision per row
- on `workflow_dispatch`, with the same `images` and `openstack_release` filters as the local script; leave both empty to force a full rebuild

## Octavia amphora images

[build-amphora-image.yml](.github/workflows/build-amphora-image.yml) builds one amphora VM image per entry of [amphora-images.yaml](amphora-images.yaml) with upstream's `diskimage-create.sh` (haproxy, amd64, qcow2, script defaults) and publishes each as its own GitHub release, twice a month (day 1 and 15, 04:00 UTC) and on `workflow_dispatch` from `main`. The `openstack_release` dispatch input limits a run to one release.

An entry is an OpenStack `release` and the `ubuntu` release of the image; a new OpenStack release is one more entry. The Octavia branch is `stable/<release>`, or `unmaintained/<release>` once upstream has renamed it. The amphora agent is installed from the same Octavia commit as the build script and octavia-lib from the head of its branch; the release notes name both commits.

| | |
|---|---|
| Tag | `amphora-<release>-<ubuntu>-<YYYYMM>-<nnn>`, e.g. `amphora-2026.1-noble-202612-001`; `nnn` counts the releases of that image in that UTC month |
| Image | `amphora-x64-haproxy-<release>-<ubuntu>.qcow2`, the same name in every release of that image |
| Checksum | `SHA256SUMS` in `sha256sum` format, check with `sha256sum -c SHA256SUMS` |
| Packages | `packages.txt`, one `<package> <version>` line per package in the image; the release notes repeat the kernel and haproxy versions |
| Address | `https://github.com/cloudification-io/images/releases/download/<tag>/<file>` |

Published releases are kept and never replaced, so an environment pins a tag. No release is marked as latest, because the newest one belongs to whichever OpenStack release was published last.

A pull request that changes the workflow or the list builds the images as a test and publishes nothing. Each test image is attached to the workflow run as an `amphora-image-<release>-<ubuntu>` artifact, which GitHub deletes after 7 days; it is for trying a change, not for an environment.

## Mirroring upstream images

[mirror-upstream.yml](.github/workflows/mirror-upstream.yml) copies the images in [mirror-images.yaml](mirror-images.yaml) from their upstream registries to `ghcr.io/cloudification-io` with `mirror-to-ghcr.sh`, on a push that changes the file and weekly (Monday 02:00 UTC). `mirror-matrix.sh` expands the file into rows for the script and for CI. After the copy, every listed tag is scanned with Trivy and the reports are published to the same GitHub Pages site as the custom image reports. Kolla entries list their `releases` and use `{release}` in the tag. An entry with `suffix_tag: true` also gets a dated copy, `<tag>-YYYYmmdd`, each time its upstream digest changes; use it for upstream tags that move, such as `latest`. A tag is copied only when its upstream digest differs from the unsuffixed copy on GHCR, so unchanged images get no new dated tag; the `force` dispatch input (or `FORCE=true`) copies everything.

### Renovate

[renovate.yml](.github/workflows/renovate.yml) runs Renovate ([renovate.json5](renovate.json5)) on the 1st of each month. When upstream has a newer build of a mirrored image, it opens one pull request for all of them. `gh workflow run Renovate` starts it by hand; add `-f dry_run=true` to only log what it would do.

Renovate tracks the first entry under `tags:` of every image without `suffix_tag`:

| Tag | Example | What is proposed |
|---|---|---|
| Dated | `ubuntu_noble-20260515` | A newer date; everything before the date stays equal |
| Ceph | `ubuntu_jammy_20.2.1-1-20260515` | A newer Ceph version, package revision or date for the same distro |
| Commit hash | `15b84102…-ubuntu_noble` | The newest commit on upstream `master` (`quay.io/airshipit` images) |

A bump adds the new tag as the first entry and keeps the old one below it:

```yaml
    tags:
      - alias: ubuntu_noble
        tag: ubuntu_noble-20261118
      - tag: ubuntu_noble-20260515
```

- Write `alias` above `tag` in the first entry, so that the alias stays with the newest tag.
- Renovate reads an image only in this layout: `source` unquoted and above `tags:`, `tags:` as the last key of the image, the first tag unquoted with nothing after it on the line, and no comment line inside the first two entries.
- Old tags are never removed. Delete an entry when no environment runs the tag; its Trivy reports go with it.
- A move to another distro or series (`ubuntu_jammy` to `ubuntu_noble`) is manual: put the new tag first.
- The image for a new upstream commit is built some time after the commit. Until then the `upstream-tags` check of the pull request fails: run it again later and merge only when it passes. If upstream never builds the image, replace the tag with one that exists.

A pull request that changes `mirror-images.yaml` or the Renovate files runs the same checks as the commands below. It fails when the first tag of an image is not read by Renovate, when its lookup fails, or when a listed tag does not exist upstream.

Renovate opens its pull request with the workflow token, so the checks on it wait for approval: someone with write access selects **Approve workflows to run** on the pull request page, and again after Renovate updates the branch. The repository setting "Allow GitHub Actions to create and approve pull requests" must stay enabled, or Renovate cannot open the pull request.

Run the Renovate commands in a normal clone: in a `git worktree` the container cannot follow the `.git` file and the commit-hash lookup fails.

```bash
# schema check
podman run --rm -v "$PWD":/repo -w /repo -e RENOVATE_CONFIG_FILE=/repo/renovate.json5 \
    renovate/renovate:44 renovate-config-validator

# extraction dry-run against the working tree, then the check of what was read
podman run --rm -v "$PWD":/tmp/repo -w /tmp/repo -e RENOVATE_PLATFORM=local -e LOG_LEVEL=debug \
    -e RENOVATE_REPORT_TYPE=file -e RENOVATE_REPORT_PATH=/tmp/repo/renovate-report.json \
    renovate/renovate:44 renovate
.github/scripts/check-renovate-pins.sh expected |
    .github/scripts/check-renovate-pins.sh check renovate-report.json

# every listed tag exists upstream
./mirror-to-ghcr.sh --dry-run
```

## Mirroring images to Docker Hub

Mirror images from `ghcr.io/cloudification-io` to `docker.io/cloudification` using [skopeo](https://github.com/containers/skopeo). The script mirrors the images listed in `IMAGES`, or discovers all packages via the GitHub API when `IMAGES` is unset.

In CI, the `mirror-to-dockerhub` job in [build-images.yml](.github/workflows/build-images.yml) runs the script after image builds, using the `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` repository secrets. Runs after `main` push and scheduled builds; a `workflow_dispatch` from any branch can preview the mirroring with the `mirror_dry_run` input.

### Prerequisites

```bash
gh auth login
skopeo login ghcr.io
skopeo login docker.io
```

### Mirror all images

```bash
bash mirror-to-dockerhub.sh
```

Preview what would be mirrored without actually copying. The preview compares manifest digests, so it needs the same registry logins as a real run:

```bash
DRY_RUN=true bash mirror-to-dockerhub.sh
```

### Mirror specific images

```bash
IMAGES=nova,horizon bash mirror-to-dockerhub.sh
```

### Mirror modes

By default all tags are mirrored (`MIRROR_MODE=all`). To mirror only clean (non-timestamped) tags:

```bash
MIRROR_MODE=clean bash mirror-to-dockerhub.sh
```

Or only the latest timestamped tag per tag prefix:

```bash
MIRROR_MODE=latest-timestamped bash mirror-to-dockerhub.sh
```

CI uses `MIRROR_MODE=recent`, the clean tags plus the latest timestamped tag per prefix, so a run does not re-inspect every historical tag:

```bash
MIRROR_MODE=recent bash mirror-to-dockerhub.sh
```

### Excluding images

All discovered packages are mirrored by default. To exclude some:

```bash
EXCLUDE_IMAGES=coredns-k8s-gateway bash mirror-to-dockerhub.sh
```
