# Consul: ReadyStack build kit

The offline build kit for the Docker image `readystack/consul:v1.16.4-CE-ubuntu24.04-r9`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [v1.16.4-CE-ubuntu24.04-r9](https://github.com/readystack-dev/consul/releases/tag/v1.16.4-CE-ubuntu24.04-r9)
- Image: [`docker.io/readystack/consul:v1.16.4-CE-ubuntu24.04-r9`](https://hub.docker.com/r/readystack/consul/tags), manifest digest `sha256:c7cf1626b44edd55f255f14e791c55127319c5c1cb22194bfe961003eb440f28`
- Product page: https://readystack.dev/products/consul
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=consul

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

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/consul/recipe. The complete kit is the release download. Each release is a tag here.
