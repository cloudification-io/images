# The Ceph version comes from the images.yaml row: matrix.sh passes it as
# OPENSTACK_RELEASE (here "release" is the Ceph tag, e.g. v20.2.4).
# Override CEPH_VERSION for a bare `docker build`.
ARG OPENSTACK_RELEASE=v20.2.4
ARG CEPH_VERSION=${OPENSTACK_RELEASE}
ARG BUILD_DATE

# Stage 0 — name the ceph image as a stage so ARG works in COPY --from
FROM quay.io/ceph/ceph:${CEPH_VERSION} AS ceph-base

# Stage 1 — patch the MGR python files using patch command
FROM debian:bookworm-slim AS patcher
ARG CEPH_VERSION

RUN apt-get update && apt-get install -y patch && rm -rf /var/lib/apt/lists/*

COPY --from=ceph-base \
    /usr/share/ceph/mgr/rook/rook_cluster.py /tmp/rook_cluster.py
COPY --from=ceph-base \
    /usr/share/ceph/mgr/nfs/cluster.py /tmp/cluster.py

# 0001 (mgr/rook) applies to every version. patches/<major>/ holds the
# mgr/nfs/cluster.py patches for that Ceph major, applied in name order:
#   0002  Rook NFS Service IPs + virtual_ip from mgr/nfs/<cluster>/virtual_ip
#         (19.x and 20.x differ: 20.x added the ingress_mode block)
#   0003  20.x only: cluster info without an orchestrator (Rook force-disables
#         its mgr module on Ceph 20.2.2-20.2.4); needed by Manila CephFS-NFS
COPY patches/ /patches/

# -F0: fail instead of applying a hunk with fuzz at the wrong place
RUN set -eu; \
    major="${CEPH_VERSION#v}"; major="${major%%.*}"; \
    test -d "/patches/${major}" || { echo "no patch set for Ceph ${CEPH_VERSION}" >&2; exit 1; }; \
    patch -F0 /tmp/rook_cluster.py /patches/0001-mgr-rook-fix-get_hosts-InternalIP.patch; \
    for p in "/patches/${major}"/*.patch; do \
      echo "applying ${p}"; patch -F0 /tmp/cluster.py "$p"; \
    done; \
    echo "All patches applied for ${CEPH_VERSION}"

# Stage 2 — final image
FROM ceph-base

COPY --from=patcher /tmp/rook_cluster.py \
    /usr/share/ceph/mgr/rook/rook_cluster.py
COPY --from=patcher /tmp/cluster.py \
    /usr/share/ceph/mgr/nfs/cluster.py
