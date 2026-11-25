# GENERATED L-009 hermetic build (--network=none, SBOM+SLSA-attestation-producing).
# Pinned bases from BASE_IMAGE_DIGESTS.lock; vendored Go tree + debs from Dockerfile.vendor.
FROM golang:1.26.11-bookworm@sha256:dc40a13b61304647ed7e5d581d246b86413dfc29d63c6d018310feb93cd98fc0 AS build_consul
COPY vendored/consul-src/ /src/
WORKDIR /src/
ENV CGO_ENABLED=0 GOTOOLCHAIN=local GOWORK=off GOFLAGS="-mod=vendor -buildvcs=false" GOPROXY=off SOURCE_DATE_EPOCH=1795161022
RUN go build -trimpath -ldflags='-s -w -X github.com/hashicorp/consul/version.GitCommit=2b5841d3f624' -o /consul . && /consul version && \
    { readelf -lW /consul | sed -n 's/.*Requesting program interpreter: \(.*\)]$/\1/p'; readelf -dW /consul | sed -n 's/.*Shared library: \[\(.*\)\]$/\1/p'; } > /consul.needs
# rs-probe: the HEALTHCHECK helper (standard library only, from the kit's rs-probe.go)
FROM golang:1.26.11-bookworm@sha256:dc40a13b61304647ed7e5d581d246b86413dfc29d63c6d018310feb93cd98fc0 AS build_rs_probe
WORKDIR /probe
COPY rs-probe.go main.go
COPY rs-probe.mod go.mod
ENV CGO_ENABLED=0 GOTOOLCHAIN=local GOFLAGS="-buildvcs=false" GOPROXY=off SOURCE_DATE_EPOCH=1795161022
RUN go build -trimpath -ldflags='-s -w' -o /rs-probe .
# the chiselled rootfs (vendored/chisel, cut by Dockerfile.vendor), the service user, the binaries
FROM ubuntu:24.04@sha256:9c7f200c07e3d4a03e7249d2c16bf66a51120fb876aa2242cf31451412543289 AS rootfs
ARG SOURCE_DATE_EPOCH=1795161022
ADD vendored/chisel/rootfs.tar /rootfs/
RUN printf 'consul:x:999:999::/consul:/bin/sh\n' >> /rootfs/etc/passwd && printf 'consul:x:999:\n' >> /rootfs/etc/group && \
    mkdir -p /rootfs/consul /rootfs/consul/data /rootfs/consul/config && chown -R 999:999 /rootfs/consul /rootfs/consul/data /rootfs/consul/config
COPY --from=build_consul /consul /rootfs/usr/bin/consul
COPY --from=build_consul /consul.needs /tmp/needs/consul
COPY --from=build_rs_probe /rs-probe /rootfs/usr/local/bin/rs-probe
RUN chmod 755 /rootfs/usr/bin/consul /rootfs/usr/local/bin/rs-probe
RUN --mount=type=bind,source=vendored/chisel,target=/chisel set -eu; \
    for n in /tmp/needs/*; do while read -r lib; do [ -n "$lib" ] || continue; \
      case "$lib" in /*) [ -e "/rootfs$lib" ] ;; *) [ -n "$(find /rootfs/usr/lib /rootfs/usr/lib64 -name "$lib" 2>/dev/null | head -1)" ] ;; esac || \
      { echo "$(basename "$n") needs $lib, which the chiselled rootfs does not have: add its slice to runtime_base.slices" >&2; exit 1; }; \
    done < "$n"; done; rm -rf /tmp/needs; \
    [ -e /rootfs/etc/os-release ] || { echo "no /etc/os-release: base-files_release-info is missing" >&2; exit 1; }; \
    [ "$(grep -c '^Package: ' /rootfs/var/lib/dpkg/status)" = "$(wc -l < /chisel/packages.tsv)" ] || \
      { echo "/var/lib/dpkg/status does not list every package of vendored/chisel/packages.tsv" >&2; exit 1; }; \
    rm -rf /rootfs/var/log/dpkg.log /rootfs/var/log/alternatives.log /rootfs/var/log/apt /rootfs/var/cache/ldconfig/aux-cache /rootfs/var/cache/fontconfig
FROM scratch
ARG SOURCE_DATE_EPOCH=1795161022
COPY --from=rootfs /rootfs/ /
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin CONSUL_BIND_INTERFACE= CONSUL_DISABLE_PERM_MGMT=true
LABEL org.opencontainers.image.title="Consul"
LABEL org.opencontainers.image.version="v1.16.4-CE-ubuntu24.04-r9"
LABEL org.opencontainers.image.licenses="MPL-2.0"
LABEL org.opencontainers.image.source="https://github.com/hashicorp/consul"
LABEL org.opencontainers.image.vendor="ReadyStack.dev"
LABEL readystack.product="consul"
LABEL readystack.edition="CE"
LABEL readystack.build_method="source-rebuild-go"
LABEL readystack.open_source_note="Last MPL-2.0 Consul; newer versions are BUSL/non-OSS"
LABEL org.opencontainers.image.description="Consul v1.16.4 (last MPL-2.0 release) built from source with ReadyStack security fixes, non-root"
LABEL org.opencontainers.image.revision="2b5841d3f6243fc9b24a5f223daeef69761e0317"
LABEL readystack.source_patches="https://github.com/ReadyStackFree/consul/tree/v1.16.4-cve-r1 (10aaa17c1f2f)"
HEALTHCHECK --interval=5s --timeout=30s --start-period=20s \
  CMD /usr/local/bin/rs-probe http://127.0.0.1:8500/v1/status/leader || exit 1
USER consul
EXPOSE 8500 8600
ENTRYPOINT ["consul", "agent", "-dev", "-client", "0.0.0.0", "-bind", "127.0.0.1"]
