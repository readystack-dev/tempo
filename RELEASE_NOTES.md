# Tempo v3.1.1 — ReadyStack release `v3.1.1-CE-ubuntu24.04-r8`

Generated 2026-12-03 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/tempo:v3.1.1-CE-ubuntu24.04-r8` (linux/amd64). Index digest `sha256:25f60a0e95b175e3403ee58c1ba7ba94be18a81811cc8213b3213b265f3b0745` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:1960945debacff660bee4593a90bfcfa3bcb132e1a87d1b77dea4b799d99b608` [`TARGET_DIGEST.txt`].
- **Upstream:** Tempo v3.1.1 built from source at `v3.1.1` of https://github.com/grafana/tempo — upstream notes: https://github.com/grafana/tempo/releases/tag/v3.1.1 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `tempo`.
- **Build:** `source-rebuild-go`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v3.1.1-CE-ubuntu24.04-r7`.

## What changed in this release

- Upstream version unchanged (v3.1.1); ReadyStack rebuild.
- Minimum dependency versions ReadyStack enforces on top of upstream (raised only where upstream's own version was lower); shipped versions from the SBOM [`docs/sbom/SBOM.json`]:
  - `github.com/go-jose/go-jose/v4` raised from upstream's `v4.1.4` to at least `v4.1.6` (shipped: `v4.1.6`)
  - `github.com/andybalholm/brotli` raised from upstream's `v1.2.2` to at least `v1.2.7` (shipped: `v1.2.7`)
  - `golang.org/x/net` raised from upstream's `v0.60.0` to at least `v0.62.0` (shipped: `v0.62.0`)
  - `github.com/klauspost/compress` raised from upstream's `v1.19.1` to at least `v1.20.2` (shipped: `v1.20.3`)
  - `github.com/apache/thrift` raised from upstream's `v0.24.0` to at least `v0.25.0` (shipped: `v0.25.0`)
  - `go.opentelemetry.io/collector/config/configgrpc` raised from upstream's `v0.153.0` to at least `v1.71.0` (shipped: `v1.71.0`)
  - `go.opentelemetry.io/collector/config/confighttp` raised from upstream's `v0.153.0` to at least `v1.71.0` (shipped: `v1.71.0`)
  - `go.opentelemetry.io/collector/client` raised from upstream's `v1.59.0` to at least `v1.71.0` (shipped: `v1.71.0`)
  - `go.opentelemetry.io/collector/component` raised from upstream's `v1.59.0` to at least `v1.71.0` (shipped: `v1.71.0`)
  - `go.opentelemetry.io/collector/component/componenttest` raised from upstream's `v0.153.0` to at least `v0.165.0` (shipped: `v0.165.0`)
  - `go.opentelemetry.io/collector/config/configopaque` raised from upstream's `v1.59.0` to at least `v1.71.0` (shipped: `v1.71.0`)
  - `go.opentelemetry.io/collector/config/configoptional` raised from upstream's `v1.59.0` to at least `v1.71.0` (shipped: `v1.71.0`)
  - `go.opentelemetry.io/collector/config/configtls` raised from upstream's `v1.59.0` to at least `v1.71.0` (shipped: `v1.71.0`)
  - `go.opentelemetry.io/collector/confmap` raised from upstream's `v1.59.0` to at least `v1.71.0` (shipped: `v1.71.0`)
  - `go.opentelemetry.io/collector/consumer` raised from upstream's `v1.59.0` to at least `v1.71.0` (shipped: `v1.71.0`)
  - `go.opentelemetry.io/collector/exporter` raised from upstream's `v1.59.0` to at least `v1.71.0` (shipped: `v1.71.0`)
  - `go.opentelemetry.io/collector/exporter/exportertest` raised from upstream's `v0.153.0` to at least `v0.165.0` (shipped: `v0.165.0`)
  - `go.opentelemetry.io/collector/otelcol` raised from upstream's `v0.153.0` to at least `v0.165.0` (shipped: `v0.165.0`)
  - `go.opentelemetry.io/collector/pdata` raised from upstream's `v1.59.0` to at least `v1.71.0` (shipped: `v1.71.0`)
  - `go.opentelemetry.io/collector/pdata/testdata` raised from upstream's `v0.153.0` to at least `v0.165.0` (shipped: `v0.165.0`)
  - `go.opentelemetry.io/collector/processor` raised from upstream's `v1.59.0` to at least `v1.71.0` (shipped: `v1.71.0`)
  - `go.opentelemetry.io/collector/receiver` raised from upstream's `v1.59.0` to at least `v1.71.0` (shipped: `v1.71.0`)
  - `go.opentelemetry.io/collector/receiver/otlpreceiver` raised from upstream's `v0.153.0` to at least `v0.165.0` (shipped: `v0.165.0`)
  - `go.opentelemetry.io/collector/service` raised from upstream's `v0.153.0` to at least `v0.165.0` (shipped: `v0.165.0`)
  - `github.com/open-telemetry/opentelemetry-collector-contrib/pkg/ottl` raised from upstream's `v0.153.0` to at least `v1.3.1` (shipped: `v1.3.1`)
  - `github.com/open-telemetry/opentelemetry-collector-contrib/pkg/sampling` raised from upstream's `v0.153.0` to at least `v0.164.1` (shipped: `v0.164.1`)
  - `github.com/open-telemetry/opentelemetry-collector-contrib/pkg/translator/jaeger` raised from upstream's `v0.153.0` to at least `v0.164.1` (shipped: `v0.164.1`)
  - `github.com/open-telemetry/opentelemetry-collector-contrib/processor/filterprocessor` raised from upstream's `v0.153.0` to at least `v0.164.1` (shipped: `v0.164.1`)
  - `github.com/open-telemetry/opentelemetry-collector-contrib/processor/spanpruningprocessor` raised from upstream's `v0.153.0` to at least `v0.164.1` (shipped: `v0.164.1`)
  - `github.com/open-telemetry/opentelemetry-collector-contrib/receiver/jaegerreceiver` raised from upstream's `v0.153.0` to at least `v0.164.1` (shipped: `v0.164.1`)
  - `github.com/open-telemetry/opentelemetry-collector-contrib/receiver/kafkareceiver` raised from upstream's `v0.153.0` to at least `v0.161.0` (shipped: `v0.161.0`)
  - `github.com/open-telemetry/opentelemetry-collector-contrib/receiver/zipkinreceiver` raised from upstream's `v0.153.0` to at least `v0.164.1` (shipped: `v0.164.1`)
  - `github.com/open-telemetry/opentelemetry-collector-contrib/processor/deltatocumulativeprocessor` raised from upstream's `v0.153.0` to at least `v0.161.0` (shipped: `v0.161.0`)
  - `github.com/open-telemetry/opentelemetry-collector-contrib/pkg/translator/azure` raised from upstream's `v0.153.0` to at least `v0.164.1` (shipped: `v0.164.1`)
- Tempo v3.1.1 is unchanged from the release this supersedes (v3.1.1-CE-ubuntu24.04-r7); this release rebuilds it. Changes: the image is rebuilt on the current ubuntu:24.04 image (sha256:261d8cb462e9…), which its maintainers updated after v3.1.1-CE-ubuntu24.04-r7 was built on sha256:9c7f200c07e3…; go.opentelemetry.io/collector/config/configgrpc and go.opentelemetry.io/collector/config/confighttp move from v0.153.0 to v1.71.0 (GHSA-vf52-ppm4-c35w), and the OpenTelemetry Collector and Collector-Contrib modules Tempo uses move with them to the versions Tempo's own main branch moved them to (Collector v1.71.0 and v0.165.0, Collector-Contrib v0.161.0 to v0.164.1, OTTL v1.3.1), with upstream's matching change to modules/distributor/receiver/shim.go. With the newer OTTL, a forwarder filter that calls Base64Decode(value) must call Decode(value, "base64") instead, as in Tempo's own main branch. Settings, ports and data volumes are those of v3.1.1-CE-ubuntu24.04-r7: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-03)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `tempo` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/tempo:v3.1.1-CE-ubuntu24.04-r8` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:1960945debacff660bee4593a90bfcfa3bcb132e1a87d1b77dea4b799d99b608`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 6 of 6 use cases passed (6 authored) against the running image [`docs/validation/test-results.json`].

## Known issues

- None recorded.

## Differences from upstream (by design)

- The upstream source is modified before the build (1 patch step) [`RSD-tempo-db23897c46`]

## Defects fixed

- 28 problems found before release and fixed before it shipped (28 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/tempo:v3.1.1-CE-ubuntu24.04-r8
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

