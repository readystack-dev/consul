[![ReadyStack](https://readystack.dev/logo.svg)](https://readystack.dev)

**Stable, Open-source Releases, Automated** · [readystack.dev](https://readystack.dev)

[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-readystack%2Fconsul-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/readystack/consul) [![Docker pulls](https://img.shields.io/docker/pulls/readystack/consul)](https://hub.docker.com/r/readystack/consul) [![Grade at release](https://img.shields.io/badge/grade%20at%20release-B%20%2872%25%29-2ea44f)](https://readystack.dev/products/consul) [![Signed: cosign](https://img.shields.io/badge/signed-cosign-2ea44f)](https://readystack.dev/keys/cosign.pub) ![SBOM: SPDX](https://img.shields.io/badge/SBOM-SPDX-2ea44f) ![Provenance: SLSA v1](https://img.shields.io/badge/provenance-SLSA%20v1-2ea44f) ![Offline rebuild: verified](https://img.shields.io/badge/offline%20rebuild-verified-2ea44f)

> **Deprecated: no longer supported.** Consul is deprecated and no longer supported by ReadyStack. HashiCorp's last open-source Consul release is v1.16.4 (MPL-2.0); every later version is under the Business Source License, which ReadyStack does not package, so there is no open-source upstream to take fixes from. This release carries ReadyStack's own fixes for CVE-2024-10005 and CVE-2024-10006, which upstream fixed only under that licence; scanners still match them by version. The v1.16.4 release stays available for existing installs, but it receives no further rebuilds or security updates. Last release: `readystack/consul:v1.16.4-CE-ubuntu24.04-r9`.

# Consul: ReadyStack build kit

The offline build kit for the Docker image `readystack/consul:v1.16.4-CE-ubuntu24.04-r9`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [v1.16.4-CE-ubuntu24.04-r9](https://github.com/readystack-dev/consul/releases/tag/v1.16.4-CE-ubuntu24.04-r9)
- Image: [`docker.io/readystack/consul:v1.16.4-CE-ubuntu24.04-r9`](https://hub.docker.com/r/readystack/consul/tags), manifest digest `sha256:c7cf1626b44edd55f255f14e791c55127319c5c1cb22194bfe961003eb440f28`
- Product page: https://readystack.dev/products/consul
- Source and build recipe: https://readystack.dev/products/consul/recipe
- Build trail: https://readystack.dev/products/consul/trail/v1.16.4-CE-ubuntu24.04-r9
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=consul

## The image

Single container, single static Go binary (CGO-free), foreground `consul agent`. Consul IS its own datastore (embedded raft + boltdb under -data-dir). Service discovery + health checking + KV store + DNS (:8600) + HTTP API (:8500). NO SQL DB, NO sidecar. The web UI is in the binary (the UI build upstream committed to the v1.16.4 tree) and is served at http://<host>:8500/ui/ when the agent runs with -ui or -dev (this image's default command uses -dev).

## Who uses Consul and why

Operations and platform teams who run many services across servers, data centres or clusters that need to find each other.

Consul keeps a registry of services. Services register themselves and find each other over DNS or HTTP, health checks keep traffic away from failing instances, and an HTTP API stores shared configuration.

A typical use: A team runs internal services on virtual machines whose addresses change as machines are replaced. Each service registers with Consul and looks up the others by name over DNS; when an instance fails its health check, it drops out of the answers until it recovers.

From the upstream project's own description: https://github.com/hashicorp/consul/blob/v1.16.4/README.md, https://developer.hashicorp.com/consul/docs/intro.

## This release

- Docker Scout policy grade at release: **B** (72%), graded 2026-11-22 with `docker scout policy` (CLI 1.26.0, docker-default configuration).
  - 1 fixable critical/high vulnerability (1 high) in 1 package, e.g. github.com/hashicorp/consul 1.18.0 (fixed in 1.20.1).
  - Docker Scout counts 7 packages with copyleft licences (GPL, LGPL, MPL), all of them operating-system packages (it counts only packages whose licence it can read; the SBOM lists every component).
- Signed with ReadyStack's release key (fingerprint `04daa92344a52dbc`): https://readystack.dev/keys/cosign.pub.
- Runs as a non-root user (`consul`).
- Attestations on the image: an SPDX SBOM and SLSA provenance v1.
- Rebuilt from this kit with network egress blocked on 2026-11-22; the rebuilt image digest is the published one.
- Base: Ubuntu 24.04.

The current grade, measured again every day, is on https://readystack.dev/products/consul.

Consul is distributed under its upstream licence (MPL-2.0); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [v1.16.4-CE-ubuntu24.04-r9 release](https://github.com/readystack-dev/consul/releases/tag/v1.16.4-CE-ubuntu24.04-r9): `ReadyStack-consul-v1.16.4-CE-ubuntu24.04-r9.tar.gz` (504.0 MB), SHA-256 `1ddf12cb5ead236f338cd549bbcec2045d239b306fe16b6701127be1ee4b57f0`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-consul-v1.16.4-CE-ubuntu24.04-r9.rebuild.json.sigstore ReadyStack-consul-v1.16.4-CE-ubuntu24.04-r9.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-consul-v1.16.4-CE-ubuntu24.04-r9.tar.gz
cd v1.16.4-CE-ubuntu24.04-r9
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-consul-v1.16.4-CE-ubuntu24.04-r9.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/consul/recipe. The complete kit is the release download. Each release is a tag here. How to report a vulnerability: [SECURITY.md](SECURITY.md).

## About ReadyStack

**Stable, Open-source Releases, Automated.** ReadyStack releases popular open-source apps every week with every available critical and high security fix applied, plus full documentation, reference data, tests and a build recipe that recreates each release bit-for-bit. Each release is rebuilt from its pinned inputs with the network off, checked against its published digest, signed, and scanned and graded again every day. The images and build kits are free, and ReadyStack is soon to be a nonprofit.

[readystack.dev](https://readystack.dev) · [All products](https://readystack.dev/products.html) · [Build kits on GitHub](https://github.com/readystack-dev) · [Defect log](https://readystack.dev/defects.html) · contact@readystack.dev

— ReadyStack · https://readystack.dev
