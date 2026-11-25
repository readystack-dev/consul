# Provenance — Consul (`v1.16.4-CE-ubuntu24.04-r9`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/hashicorp/consul
- Revision built: `v1.16.4` (commit `2b5841d3f6243fc9b24a5f223daeef69761e0317`)
- Source tree: `fed15f67fb0cd2b93301c46ea33c61b4dbab2c7c070eff1fab00b3b4f1f79ec3` over 10293 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1795161022` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/consul:v1.16.4-CE-ubuntu24.04-r9` — index digest `sha256:da1bfb2bc9b3529ddc1af5d93c1d9d1dc46aa3cc7aa51348bd67513f29f2db7b` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:c7cf1626b44edd55f255f14e791c55127319c5c1cb22194bfe961003eb440f28` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/consul:v1.16.4-CE-ubuntu24.04-r9`

## Pinned inputs, and why

- 69 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, dependency versions readystack sets 39, pins in the kit's dockerfiles 16, readystack's build engine 5, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-consul-v1.16.4-CE-ubuntu24.04-r9.trail.json`, published beside this archive and signed with the release key (`ReadyStack-consul-v1.16.4-CE-ubuntu24.04-r9.trail.json.sigstore`), and readable at https://readystack.dev/products/consul/trail/v1.16.4-CE-ubuntu24.04-r9.

