# phytozome GO JalviewJS component

This repository owns the JalviewJS runtime bundle and PHgo-specific integration
for multiple sequence alignment editing. The main application's Canvas and
snapshot orchestration remain in
[`phytozome-go`](https://github.com/KiriKirby/phytozome-go).

## Contents and build

- `jalviewjs/` is the complete browser runtime bundle embedded by phytozome GO.
- `patch-msa-controls.cjs` contains PHgo's compatibility patches to generated
  SwingJS classes. It accepts the `swingjs/j2s` directory as its first argument.
- `jalviewjs/phgo-bridge.js` and its Node regression checks define the bridge
  between JalviewJS and the PHgo session service.

The runtime identifies its upstream origin in
`jalviewjs/swingjs/j2s/.build_properties` (JalviewJS commit `0df0d85`). To
rebuild from that upstream bundle, copy its deployable JalviewJS directory into
`jalviewjs/`, apply the PHgo patches, run
`node jalviewjs/phgo-bridge.test.mjs`, then publish the complete `jalviewjs/`
directory as the versioned Release archive. Do not strip the upstream examples,
licenses, or runtime files required by its pages.

The application pins the runtime archive and SHA-256 in
`internal/phylo/jalviewjs-release.json`, then stages it before packaging.

## Licensing and provenance

The PHgo-authored bridge and patches are covered by `LICENSE-PHGO-CPAL`.
JalviewJS remains under the license in `jalviewjs/LICENSE`; SwingJS and bundled
third-party files retain their included upstream notices. This repository does
not relicense JalviewJS or its dependencies.
