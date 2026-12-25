# tebako-packages/hello

Feedstock for **GNU hello** — the template prover for the
[`tebako-packages`](https://github.com/tebako-packages/index) feedstock
model (one repo per package, release line per upstream version).

- `Tebakofile` — upstream source (url + sha256), link mode, platforms,
  declared executables, imaging exclusions (`exclude:`, spec 13 §9),
  pinned factory-tool release.
- `tools/` — the build machine: `emit_matrix`, `build`, `boot_smoke`,
  `stage`, `publish` (see `docs/conventions.md` in the index repo).
- `manifests/payload.yaml` — spec-03 manifest template, filled by
  `tools/stage`.
- `.github/workflows/build-payload.yml` — recipe → matrix build →
  boot-smoke → release.

Local build (one leg):

```console
$ tools/build Tebakofile 2.12 aarch64-macos   # fetch+verify, make, pack
$ tools/boot_smoke out/aarch64-macos          # run hello from the image
$ tools/stage out/aarch64-macos aarch64-macos # dist/hello-2.12-*.tfs + manifest
```

Releases carry per-triplet payload images (`hello-<version>-<triplet>.tfs`),
manifests, `SHA256SUMS`, the resolved `tpkg-registry.yaml` (the spec 04 §2
`payloads:` shape), and — per the recipe's `signing:` block (spec 09 §9) — a
detached OpenPGP `.asc` per image plus `SHA256SUMS.asc` and
`tpkg-registry.yaml.asc`, all signed by the tamatebako root's CI signing
subkey (the registry pins the primary keyid `efc3c250f7862a48`).

## The SBOM lane (the metanorma#168 feedstock template)

Every leg emits `hello-<version>-<triplet>.cdx.json` (CycloneDX 1.6)
into its dist artifact, and the publish job ships it beside the payload
with the same trust treatment as every other served name. tebako#1124's
standing rules bind: components carry **purl + sha256**.

- **Generation (per leg, tools/stage).** The pinned CLI's `sbom` verb
  (tebako#1120) in COMPLETE mode: `tebako sbom <image.tfs> --closure
  <upstream closure> --ecosystem generic --triplet <triplet>`. The input
  of record is the recipe's sha256-pinned upstream tarball rendered as
  the one `<name>-<version> <sha256>` closure row. Deterministic: the
  timestamp reads `SOURCE_DATE_EPOCH` pinned at the feedstock commit
  (spec 13 §5a). **Activation is the pin, never a workflow edit**: an
  older tools pin probes out and the step skips LOUDLY.
- **Signing (the offline GPG lane).** The publish job produces a
  detached `.cdx.json.asc` with the SAME CI signing subkey material
  `tebako publish --sign` consumes (`TEBAKO_CI_SIGNING_KEY`, the
  recipe's `signing.keyid`). Declared-signing + absent secret fails
  closed before any upload; skip-if-current like the CLI's own uploads.
- **The registry sidecar.** Each platform entry gains the additive
  `sbom: {artifact, sha256}` pin, re-rendered from the release's OWN
  served digests by `tools/render_sbom_sidecars.rb` at every publish —
  the L3 mirror-by-value rule.
- **The smoke (report-only, never fails).** The publish job runs
  osv-scanner over every staged SBOM — tebako#1124's universal
  acceptance proof. osv-scanner is pinned in Tebakofile's `sbom:` block,
  sha256-verified at fetch and cross-checked against the release's own
  `osv-scanner_SHA256SUMS`.
