# Consul v1.16.4 — ReadyStack release `v1.16.4-CE-ubuntu24.04-r9`

Generated 2026-11-22 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/consul:v1.16.4-CE-ubuntu24.04-r9` (linux/amd64). Index digest `sha256:da1bfb2bc9b3529ddc1af5d93c1d9d1dc46aa3cc7aa51348bd67513f29f2db7b` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:c7cf1626b44edd55f255f14e791c55127319c5c1cb22194bfe961003eb440f28` [`TARGET_DIGEST.txt`].
- **Upstream:** Consul v1.16.4 built from source at `v1.16.4` of https://github.com/hashicorp/consul — upstream notes: https://github.com/hashicorp/consul/releases/tag/v1.16.4 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `consul`.
- **Build:** `source-rebuild-go`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v1.16.4-CE-ubuntu24.04-r8`.

## What changed in this release

- Upstream version unchanged (v1.16.4); ReadyStack rebuild.
- Minimum dependency versions ReadyStack enforces on top of upstream (raised only where upstream's own version was lower); shipped versions from the SBOM [`docs/sbom/SBOM.json`]:
  - `github.com/golang-jwt/jwt/v4` raised from upstream's `v4.5.0` to at least `v4.5.2` (shipped: `v4.5.2`)
  - `github.com/sirupsen/logrus` raised from upstream's `v1.9.0` to at least `v1.9.1` (shipped: `v1.9.1`)
  - `golang.org/x/oauth2` raised from upstream's `v0.13.0` to at least `v0.27.0` (shipped: `v0.27.0`)
  - `golang.org/x/crypto` raised from upstream's `v0.14.0` to at least `v0.56.0` (shipped: `v0.58.0`)
  - `golang.org/x/net` raised from upstream's `v0.17.0` to at least `v0.62.0` (shipped: `v0.62.0`)
  - `google.golang.org/protobuf` raised from upstream's `v1.31.0` to at least `v1.33.0` (shipped: `v1.33.0`)
  - `golang.org/x/text` raised from upstream's `v0.13.0` to at least `v0.41.0` (shipped: `v0.43.0`)
  - `github.com/hashicorp/go-retryablehttp` raised from upstream's `v0.6.7` to at least `v0.7.7` (shipped: `v0.7.7`)
- Consul v1.16.4 is unchanged from the release this supersedes (v1.16.4-CE-ubuntu24.04-r8); this release rebuilds it. Changes: the image is rebuilt on the current ubuntu:24.04 image (sha256:9c7f200c07e3…), which its maintainers updated after v1.16.4-CE-ubuntu24.04-r8 was built on sha256:2198e4c65076…. Settings, ports and data volumes are those of v1.16.4-CE-ubuntu24.04-r8: replace the container with this image on the same volumes.

## Security status at release (measured 2026-11-20)

- **Docker Scout:** 0 fixable critical/high vulnerabilities after 2 OpenVEX statements of ours (`docs/security/VEX.openvex.json`; Docker Scout's default policy does not read them and counts each as fixable); runs as `consul` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/consul:v1.16.4-CE-ubuntu24.04-r9` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:c7cf1626b44edd55f255f14e791c55127319c5c1cb22194bfe961003eb440f28`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 6 of 6 use cases passed (6 authored) against the running image [`docs/validation/test-results.json`].

## Known issues

- **low** (ReadyStack package): Documentation: The image is built from ReadyStackFree/consul tag v1.16.4-cve-r1, as every handbook says; MANIFEST label says upstream's source (same class as the carried README/PROVENANCE defects). [`RSD-consul-ccdcfec4ef`]
- **low** (ReadyStack package): VERIFY.md: Count omits the VEX qualification (carried). [`RSD-consul-e709eda8d1`] (carried from `v1.16.4-CE-ubuntu24.04-r2`, recorded there as `RSD-consul-066420ba6c`)
- **low** (ReadyStack package): Docker Hub README: Count omits the VEX qualification (carried). [`RSD-consul-40dd9c0d1f`] (carried from `v1.16.4-CE-ubuntu24.04-r2`, recorded there as `RSD-consul-2e0af1c1bd`)
- **low** (ReadyStack package): Docker Hub README: The image is built from the fork, not official upstream source (carried). [`RSD-consul-806715ab19`] (carried from `v1.16.4-CE-ubuntu24.04-r2`, recorded there as `RSD-consul-95739bc1e3`)
- **low** (ReadyStack package): PROVENANCE.md: Provenance omits the fork the image is built from (carried). [`RSD-consul-8ad4620801`] (carried from `v1.16.4-CE-ubuntu24.04-r2`, recorded there as `RSD-consul-4c996a62fd`)
- Open review finding about the release notes of `v1.16.4-CE-ubuntu24.04-r2`, carried to this release because nothing shows it no longer applies: Line 9 names hashicorp/consul as the build source; line 26 says the fork (carried). [`RSD-consul-a86d03582f`]
- Open review finding about these release notes (they are rendered from the defects ledger, and the next review checks them again): Scout does not count each of the 2 statements: its fixable-vulnerabilities policy reports 1 high in 1 package; CVE-2024-10006 is medium and outside the critical/high count. [`RSD-consul-9927d033b7`]

## Defects fixed

- 25 problems found before release and fixed before it shipped (25 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/consul:v1.16.4-CE-ubuntu24.04-r9
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

