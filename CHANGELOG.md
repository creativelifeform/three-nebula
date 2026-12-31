# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## `v13.4.0` — Iris - 2026-12-31

A backward-compatible, additive minor — the **content-addressed assets** release. Serialized systems can now reference a sprite texture by content hash instead of embedding it, so texture bytes can live on a CDN and be fetched and decoded once per load. Fully opt-in; existing inline-base64 systems are untouched.

### Added

- **Content-addressed texture references.** A `Texture` initializer may carry a `textureRef: { hash, mime }` in place of (or alongside) the inline base64 `texture`. You supply a `resolveAsset(ref) => Promise<url>` via the options argument to `System.fromJSONAsync`, and the library loads the texture from the resolved URL:
  ```js
  const system = await System.fromJSONAsync(json, THREE, {
    resolveAsset: async ({ hash, mime }) => `https://cdn.example.com/${hash}`,
  });
  ```
  - **Content-addressed** — `hash` is the asset's identity (sha256 over the raw bytes). The same texture reused across systems resolves to the same hash and is fetched + decoded **once per load** (built-in dedup cache).
  - **CDN-friendly** — lift texture bytes out of the JSON and serve them from a CDN keyed by hash (immutable, cacheable). Ideal for editors/galleries shipping many systems.
  - `textureRef` takes precedence over an inline `texture` when both are present; a `textureRef` with no `resolveAsset` supplied rejects with a clear error.
- **New public API / types** — the `resolveAsset` option on `System.fromJSONAsync`, plus exported types `AssetRef`, `AssetResolver`, `FromJSONAsyncOptions`.

### Notes

- Purely additive — inline base64 `texture` works exactly as before and needs no resolver. Producing, hashing, storing and deduplicating refs is the consumer's job; the library only *reads* them.
- A `load-texture-from-uri` sandbox example demonstrates the full `textureRef → resolveAsset → URL` path.

## `v13.3.0` — Helix - 2026-09-19

A backward-compatible, additive minor — the **flow & shapes** release. Two new flow-field behaviours make organic, swirling motion first-class, and four parametric emission zones open up a whole category of AoE/spell shapes. Everything is opt-in, deterministic (seeded, spec 02), and applies over the untouched existing API — nothing changes for effects that don't use it.

### Added

- **`Vortex` behaviour** — a coherent tangential swirl around an axis, with optional inward/outward `pull` and radial `falloff`. For vortices, spell charge-ups, tornados and orbiting motes. Applied to particle **velocity** (not acceleration), so it isn't subject to the `Force` 1:100 (MEASURE) scaling; deterministic by construction.
- **`CurlNoise` behaviour** — drives particles with the **curl of a seeded Perlin field**. Because it's the curl of a vector potential it's divergence-free, so particles roil and fold without clumping — the standard for organic turbulence (smoke, fire, dust, energy). Seeded via `mulberry32` (never `Math.random`), so the same seed yields the same flow everywhere.
- **Parametric emission zones — `RingZone`, `DiscZone`, `CylinderZone`, `ConeZone`.** Uniform-sampled, deterministic, axis-aligned to +Y (arbitrary axis is a follow-up). Summoning circles / frost novas (ring, disc), pillars / beams (cylinder), cones of cold / sprays (cone).
  - **Planar zones (Ring, Disc) are emission-first**: `supportsCrossing` is `false`, so a `CrossZone` using them warns rather than misbehaving.
  - **Solid zones (Cone, Cylinder) are true 3D boundaries**: `_dead` kills particles that leave the volume; `CylinderZone` also reflects off the side wall (`_bound`).
- All five new types round-trip through `System.fromJSON` (`SUPPORTED_JSON_BEHAVIOUR_TYPES` / `SUPPORTED_JSON_ZONE_TYPES`), and the debug renderer draws wireframes for the new zones.

### Notes

- `Vortex` and `CurlNoise` write to `particle.velocity`, so magnitudes are intuitive (tune in the hundreds) — they do **not** use the `Force` ×100 convention.
- The new zones sample uniformly by area/volume (unlike the older `SphereZone`, whose sampling clusters toward the centre — left unchanged for compatibility).

## `v13.2.0` - 2026-09-13

A backward-compatible, additive minor that polishes the `RibbonRenderer` introduced in 13.1.0. Ribbons now look smooth by default — soft-edged and free of the bright banding that clustered or bursty emission used to produce. No API changes; existing ribbons render better with no code changes, and the new behaviour is controllable via renderer options.

### Added

- **`RibbonRenderer` soft edge (default on).** A built-in alpha-map edge falloff gives ribbons a soft, feathered border instead of a hard-cut strip. Toggle with the `softEdge` option (default `true`).
- **`RibbonRenderer` tangent smoothing.** The strip's tangents are averaged over a window along the spine, removing kinks from noisy particle motion. Tune with the `smoothing` option (default `2`).

### Fixed

- **`RibbonRenderer` bright banding from clustered emission.** Coincident/stacked spine points (e.g. many particles emitted at once, or an emitter that pauses in place) are now deduped, so additive over-draw no longer produces bright ribs across the ribbon. This is the same idea as a trail renderer's "minimum vertex distance". Ribbons fed a clean spine are unchanged.

## `v13.1.0` - 2026-09-11

A backward-compatible, additive minor. Introduces **emitter hierarchy** (spec 01): a child emitter can be nested under a parent and is instanced **once per parent particle**, riding it — so effects that live on individual particles ("every spark leaves its own smoke trail") become expressible. The core is backward-compatible; everything below is additive, and a childless emitter behaves exactly as before. Also fixes a long-standing `SphereZone` centre bug.

### Added

- **Nested child emitters via `children[]`.** Each emitter may carry child emitter templates, instanced per parent particle and recycled through a per-node pool (bounded by *live* particles, not cumulative spawns; global cap with a drop-newest overflow policy). Loadable from JSON (`fromJSON`/`fromJSONAsync`) or built in code with `emitter.addChild(child)`. Tree depth is capped (`System.maxEmitterDepth`, default 4).
- **Per-channel inheritance** — a child's `position` / `rotation` / `scale` can each `always` track the parent particle, snapshot it `onCreate`, or ignore it (`none`). Flipping `position` from `always` to `onCreate` turns an attached trail into a left-behind band.
- **Orphan policy** — when a parent particle dies, its child instances either `detach` (their particles live out their lives — the default) or `kill` (die with it).
- **Event bursts** — a child with `trigger: 'death'` is instanced at the parent particle's death position and outlives it (fireworks). Default `trigger: 'spawn'` is the attachment behaviour above.
- **`RibbonRenderer`** — connects an emitter instance's particles into one continuous, camera-facing strip (one ribbon per instance), with width from particle scale, per-vertex colour/alpha, and `stretch`/`tile` UVs.
- **Particle stamps `emitterId` (source node) and `emitterInstanceId` (source instance)** — additive metadata that renderers can group or filter on.
- Child instance streams are seeded from `hash(nodeId, parentParticleId)`, so nested output is fully reproducible (builds on 13.0.0 determinism).

### Fixed

- **`SphereZone(centerX, centerY, centerZ, radius)` ignored `centerY` and `centerZ`**, collapsing the centre to `(centerX, centerX, centerX)`. The centre is now `(centerX, centerY, centerZ)`. The single-argument `SphereZone(radius)` form (origin-centred) is unchanged. This changes spawn positions only for systems that used the four-argument form with unequal coordinates.

## `v13.0.0` - 2026-08-22

Introduces **deterministic simulation**: give a system a seed and it reproduces its output exactly — the same seed produces the same result, on any machine — which unlocks reproducible previews, thumbnails, tests and replays. The public API is backward-compatible (everything new is additive), but reproducibility and output behaviour changed, so this is a major release. Most consumers need no code changes; see the [Determinism & seeding](./README.md#determinism--seeding) section and the two upgrade notes below. `three`'s supported range is unchanged.

### Breaking

- **The engine no longer draws from the global `Math.random`.** Each system now advances its own isolated, seeded stream. If you seeded `Math.random` globally to make particle output reproducible (a common trick), that no longer has any effect — use `system.setSeed(seed)` instead, which is the supported and much stronger way to get reproducible output. Systems that don't seed still vary run to run as before.
- **Default particle arrangements differ from 12.x.** Because the random source changed, the same system renders a different (still random) arrangement than it did in 12.x. If you keep your own visual or snapshot baselines of three-nebula output, re-generate them.
- **Particle `id` format changed** from a UUID (`particle-<uuid>`) to a deterministic `particle-<emitterSeed>-<spawnIndex>`. Ids remain unique and opaque; this only affects code that parsed or pattern-matched on the old format.

### Added

- **Seeded determinism via `System.setSeed(seed)`.** Sets the root of a seed hierarchy (`system → emitter → particle`), so every emitter and particle derives a stable stream and the whole simulation is reproducible from the seed. The seed can also be passed as the third `System` constructor argument. By default the seed is random, so nothing changes unless you opt in. Drive the sim with a fixed number of `system.update()` calls for byte-identical output every run.
- **Fixed-timestep real-time driver `System.tick(realDeltaSeconds)`.** Advances the simulation in fixed steps based on real elapsed time, so playback runs at the correct speed regardless of the display's refresh rate — unlike calling `update()` once per frame, which runs ~2× too fast on a 120Hz display. Catch-up after a long stall (e.g. a backgrounded tab) is clamped so the sim can't spiral. Tunable via `system.fixedTimeStep` and `system.maxSubSteps`. `update(dt)` remains the single-fixed-step primitive for deterministic/offline stepping and for games driving their own loop.

### Fixed

- **`GPURenderer` particles stopped rendering after a period of heavy churn.** The renderer assigned each particle id a permanent buffer slot and never released it; with deterministic per-spawn ids this grew without bound and eventually pushed slots past the buffer's capacity, silently dropping particles (sooner on high-refresh displays). Buffer slots are now recycled on particle death, bounding the slot space by concurrent live particles.

## `v12.1.0` - 2026-08-09

Adds optional WebGPU support via a new `three-nebula/webgpu` entry point. This is a backward-compatible, additive release — the core package and every existing renderer are unchanged, and the supported `three` range for the core is the same.

### Added

- **A WebGPU `GPURenderer`, published at the `three-nebula/webgpu` subpath.** A node/TSL batched particle renderer that draws every particle as a camera-facing instanced quad (`SpriteNodeMaterial`) in a single draw call, packing multiple textures into an atlas. Import it with `import { GPURenderer } from 'three-nebula/webgpu'` and use it under three's `WebGPURenderer`. Validated for visual parity with `SpriteRenderer`.
  - **The WebGPU entry requires a modern `three`** — one that ships `three/webgpu` and `three/tsl` (roughly `three` r167+). This applies only if you import `three-nebula/webgpu`; the core `three-nebula` package's supported `three` range is unchanged.
  - Its type declarations are hand-authored and shipped at the subpath (three's TSL node types are too complex for `tsc`'s declaration emit to serialize).
- The existing CPU-material renderers (`SpriteRenderer`, `MeshRenderer`) also work unchanged under three's `WebGPURenderer`.

## `v12.0.1` - 2026-08-03

### Fixed

- **`GPURenderer` systems with multiple (or large) textures rendered as blocky, aliased squares** after the `three` r127→r185 upgrade. The texture atlas is uploaded once, then resized and redrawn as textures load; under modern `three` / WebGL2 that in-place re-upload no longer regenerates the texture's mipmaps, so trilinear minification fell back to an un-mipped base level and aliased the large tiles. The atlas texture is now recreated from the final canvas so its mipmaps generate cleanly, restoring smooth minification. Systems with a single small texture were largely unaffected.

## `v12.0.0` - 2026-08-01

three-nebula is now written in TypeScript and ships its own type declarations. The runtime is behaviour-preserving — every conversion stage was validated against a visual-regression golden master and the full test suite — so this is a types-and-tooling release, not a behavioural rewrite.

### Breaking

- **First-party types now ship with the package.** If you installed `@types/three-nebula` from DefinitelyTyped, uninstall it — the bundled declarations supersede it and keeping both will produce conflicting types. That package is now superseded and should be deprecated by its maintainer.
- **`@types/three` is a new optional peer dependency.** TypeScript consumers should have it installed so the `three` types our signatures reference resolve (the `three` build we target ships no bundled declarations). JavaScript consumers are unaffected.
- **The vendored three r106 math snapshot has been removed.** `Vector3` / `Euler` / blending constants now resolve against your installed `three` instead of a frozen r106 copy, so this math tracks your `three` version. Behaviour is unchanged for the supported range (`three` `>=0.122.0`), the bundle is smaller, and the package still ships zero runtime dependencies.
- **The deprecated synchronous `System.fromJSON` is fixed:** it previously passed the `THREE` namespace into the `preParticles` slot, leaving `system.preParticles` set to the three namespace object. It now reads `preParticles` from the JSON, matching `System.fromJSONAsync`. Prefer `fromJSONAsync`.

### Added

- First-party TypeScript declarations, emitted to `dist/types` and advertised via the package `types` field and an `exports` `types` condition — resolved automatically, with no separate `@types` install.

### Changed

- The entire `src/` is converted to TypeScript and compiled under `strict` (with `strictPropertyInitialization` off, since fields are declared and assigned in `reset()`/`init()` called from constructors). There is no `any` on the public API surface.
- Replaced ESLint with oxlint (which works with the native TypeScript compiler) and added a Prettier format gate; added a `tsc --noEmit` typecheck gate. All run in CI and the pre-commit hook.

### Removed

- The vendored `core/three` r106 math snapshot (see Breaking, above).
- ESLint and its configuration, replaced by oxlint.

## `v11.1.2` - 2026-07-27

### Fixed

- Renderers no longer log to the console in production. `__DEV__` is a function that was never invoked, so its dev-only guards were always truthy — `BaseRenderer` logged its renderer type on every init, and the GPU renderer's texture atlas logged on every texture add and rebuild, in every environment. Thanks to [@wmcmurray](https://github.com/wmcmurray) for reporting and fixing this in [#205](https://github.com/creativelifeform/three-nebula/pull/205)
- `__DEV__` no longer throws a `ReferenceError` in the browser. It referenced the bare `process` global (undeclared outside Node), so once the guard above was actually invoked it crashed the GPU renderer's texture atlas; it is now guarded with `typeof process`
- Fixed the README quickstart example, which was missing the `SpriteRenderer` import and a render loop and so never rendered, and refreshed other stale references. Thanks to [@wmcmurray](https://github.com/wmcmurray) for [#204](https://github.com/creativelifeform/three-nebula/pull/204)

### Changed

- Modernised the development sandbox onto `three@0.185` and Vite, converting its experiments to ES modules so it exercises the same `three` version the library targets (`npm run sandbox`). Development-only; not part of the published package

## `v11.1.1` - 2026-07-23

### Fixed

- `fromJSONAsync` now preserves the declared order of emitters, and of the initializers within an emitter. They were previously assembled in async completion order, so once an initializer loaded a texture asynchronously the emitters — and an emitter's initializers — could come back reordered (and non-deterministically, depending on load timing). `system.emitters[i]` now reliably corresponds to `json.emitters[i]`. The synchronous `fromJSON` path was already order-correct and is unaffected
  - Note for consumers: if you snapshot or pixel-test particle output, you may need to re-baseline. Correcting the order changes the seeded-RNG draw sequence, so particle arrangements differ — same system, same behaviour, different positions. Systems whose initializer arrangement isn't reorder-sensitive are unaffected (byte-identical)

## `v11.1.0` - 2026-07-17

### Changed

- Migrated the build from Babel/webpack to Vite, and the tests from Mocha to Vitest

### Fixed

- `fromJSON` / `fromJSONAsync` now read the emitter `damping` property, which was previously ignored and silently reverted to the default on load

## `v11.0.0` - 2026-07-14

### Changed

- Upgraded supported `three` from r127 to r185. Rendered output differs on modern three (sRGB output, physically-correct lighting) — validate your scenes
- Upgraded `uuid` from v3 to v11
- CI now runs on Node 20 / 22 (dropped 12 / 14) and no longer depends on the unmaintained `bundlesize`

### Added

- Deterministic visual-regression harness (`vr/`) that diffs the example renders against a committed golden master

### Fixed

- Ported the Snow example off three's removed `Geometry.vertices` API

## `v10.0.3` - 2021-11-05

### Changed

- All current security vulnerabilities in dependencies have been resolved
- Node v10 support dropped in dev due to webpack / babel upgrades, this version has been removed from CI

## `v10.0.2` - 2021-08-02

### Fixed

- Security vulnerabilities in dependencies
- https://github.com/creativelifeform/three-nebula/issues/66 (thanks to [MasatoMakino](https://github.com/MasatoMakino) for their contribution!)
- https://github.com/creativelifeform/three-nebula/issues/167 (thanks to [MasatoMakino](https://github.com/MasatoMakino) and [bendxr](https://github.com/bendxr) for their contribution!)

## `v10.0.1` - 2021-04-08

### Fixed

- Security vulnerabilities in dependencies
- https://github.com/creativelifeform/three-nebula/issues/61 (thanks to [MasatoMakino](https://github.com/MasatoMakino) for their contribution!)

## `v10.0.0` - 2020-12-06

### Added

- Separate build scripts for `cjs` and `esm`
- Github action for automatic publishing based on version tags
- Module path to `package.json`

### Removed

- `./build` directory from the repo - this will be present in npm when published

### Changed

- `main` property of the `package.json` now points to the `cjs` entry point

## `v9.0.5` - 2020-11-26

### Added

- Options for forcing the usage of the desktop or mobile gpu renderers if required

## `v9.0.4` - 2020-11-20

### Added

- `destroy` method to `GPURenderer` and `TextureAtlas`
- `texture-atlas-disposal` experiment to sandbox to test out the new functionality

### Changed

- `System.destroy()` will now call through to its renderers' destroy methods if they exist

## `v9.0.3` - 2020-11-15

### Fixed

- Bug where moving between pages in the website caused the `GPURenderer` to break

## `v9.0.2` - 2020-11-14

### Added

- Desktop and mobile GPU renderers as floating point textures are not supported on many mobile devices

### Fixed

- [#127](https://github.com/creativelifeform/three-nebula/issues/127)

## `v9.0.1` - 2020-11-12

### Fixed

- Docs that incorrectly listed the object placed on the window as `System` rather than `Nebula` when using the library via a script tag

## `v9.0.0` - 2020-11-11

Huge props to contributor [Michael "Manthrax" Schlachter](https://github.com/manthrax) for his awesome work on this PR!

### Added

- `TextureAtlas` module
- Sandbox experiment for supporting a system using the GPURenderer with multiple textures
- [`potpack`](https://github.com/mapbox/potpack) dependency for performant texture atlas packing

### Changed

- `GPURenderer` now uses a dynamic texture atlas for all textures.
- Shaders have been updated to support this

### Fixed

- [#118](https://github.com/creativelifeform/three-nebula/issues/118)
- `UniqueList` performance issues

## `v8.0.0` - 2020-11-05

### Fixed

- Bug in `GPURenderer` module which made it incompatible with the WebGL2 function name changes in `three@0.122.0`

### Removed

- Redundant sandbox experiments

## `v7.0.1` - 2020-11-03

- Added more stuff to ``.npmignore`

## `v7.0.0` - 2020-11-03

### Fixed

- The `fromJSONAsync` function can now take an options arg, but it was defaulting `shouldAutoEmit` for the system to `false`. This was actually a mistake, it should have been defaulting it to `true`.

## `v6.0.5` - 2020-11-03

### Changed

- Sandbox HTML has been locked to request three r112 as a newer version breaks the `GPURenderer` due to issue #117

## `v6.0.4` - 2020-10-28

### Added

- Website sitemap and sitemap generator script
- Robots.txt

### Removed

- Unused 3D gfx files

## `v6.0.3` - 2020-10-28

### Fixed

- Spectrum logo in nav, removed in favour of chat text link
- Site should now be indexed

## `v6.0.2` - 2020-10-28

### Fixed

- Website homepage features spacing on mobile and tablet

## `v6.0.1` - 2020-10-27

### Added

- Links to feature sections on website homepage

### Fixed

- All links to the website from docs and internally now point to production URL

## `v6.0.0` - 2020-10-27

### Added

- Website, logo and documentation
- `GPURenderer` for better sprite system performance
- More tests

### Removed

- IE11 support

## `v5.1.1` - 2020-01-12

### Fixed

- [#84](https://github.com/creativelifeform/three-nebula/issues/84)

## `v5.1.0` - 2019-12-29

### Fixed

- [#77](https://github.com/creativelifeform/three-nebula/issues/77)

## `v5.0.3` - 2019-12-24

### Fixed

- Broken examples that used the `LegacyJSONLoader`

## `v5.0.2` - 2019-12-14

### Added

- Tests for `utils/PUID` and `renderer/MeshRenderer`

### Fixed

- Security vulnerabilities

## `v5.0.1` - 2019-09-02

### Fixed

- Emitters will now accept 0 as an allowed value for `totalEmitTimes` and `life` and not default to `Infinity` in these cases
- Behaviours will now accept 0 as an allowed value for `life` and not default to `Infinity` in these cases
- Security vulnerabilities

### Added

- Tests to cover this

## `v5.0.0-alpha` - 2019-07-09

### Added

- `docs-build` script which installs esdoc, builds the docs, then uninstalls it to get around the security vulns

### Changed

- Moved `three` to a peer/dev dependency
- Have copied core math classes which are absolutely needed internally, other dependencies are now passed in to functions/constructors as arguments
- Tests and examples all updated to be working
- Updated to webpack 4
- Updated to babel 7
- Bundle size is now **~103kb**

## `v4.0.4` - 2019-06-27

### Changed

- Emitters and behaviours will now ensure that non-nullable properties which can be either a number or infinite will default to `Infinity` if `null` is supplied eg., `life` & `totalEmitTimes`

### Added

- Tests covering this change

## `v4.0.4` - 2019-06-22

### Fixed

- Security vulnerabilities re: [`esdoc`](https://github.com/esdoc/esdoc/issues/542)

### Removed

- `esdoc`, `esdoc-standard-plugin`, `esdoc-ecmascript-proposal-plugin` dev deps

## `v4.0.3` - 2019-05-06

### Removed

- `jquery` and other unused dev dependencies

## `v4.0.2` - 2019-04-06

### Fixed

- Fixed README reference to wrong name

## `v4.0.1` - 2019-04-05

### Fixed

- Restored the `canUpdate` property and the improved `destroy` method which seem to have been lost in a PR revert/restore attempt gone wrong

## `v4.0.0` - 2019-04-05

### Changed

- Library name changed internally to `three-nebula`
- The `core/Proton` class is now `core/System`
- README, docs and source code all updated to reflect this change

## `v3.2.0` - 2019-03-29

### Added

- `canUpdate` property to the core particle system class

### Changed

- The `canUpdate` property is now checked within the `update` method to ensure safe updates
- `destroy` now toggles the `canUpdate` property internally to ensure that emitter updates are blocked while destroying to prevent errors occurring when destroying a system that is animating

## `v3.1.1` - 2019-03-27

### Fixed

- Security vulnerabilities in node modules

### Removed

- `istanbull-coveralls` dev dependency, it had security vulnerabilities

## `v3.1.0` - 2019-03-22

### Added

- `fromJSONAsync` method to `core/Proton` class for loading JSON systems asynchronously. This ensures all textures can be fully loaded before attempting to render the system.

### Fixed

- https://github.com/rohan-deshpande/three-proton/issues/38

## `v3.0.0` - 2019-03-01

### Added

- The `emitterBehaviours` array property to the `Emitter` class
- An API to facilitate interacting with this array
- An `updateEmitterBehaviours` method. This is called from within the main `update` method
- An example to show emitter behaviours working
- Tests covering new functionality

### Removed

- The `BehaviourEmitter` class. All functionality is now bundled into the `Emitter` class. This is a breaking change.

## `v2.3.0` - 2019-02-27

### Added

- The ability to set mesh material blending mode correctly from a string via the `fromJSON` method for the `BodySprite` initialiser
- Unit tests covering this

## `v2.2.0` - 2019-02-17

### Added

- `setRotation` method to `Emitter` class
- `rotation` prop extraction when building emitters via the `core/fromJSON` method
- `isEnabled` property to both initializers and behaviours
- `mutate` method to behaviours that perform internal logic
- Test coverage for new functionalities

### Changed

- The behaviour `applyBehaviour` method now checks to see if the behaviour is enabled or not before applying behaviour logic to the particle/emitter via a new `mutate` method

## `v2.1.0` - 2019-01-19

### Added

- `totalEmitTimes` and `life` JSON props for emitters

## `v2.0.0` - 2019-01-07

### Added

- `initializer/Velocity` module
- `VectorVelocity`, `PolarVelocity` and `RadialVelocity` classes to break up mixed argument types
- `math/ColorSpan` class, which is to be specifically used for spans of colors that can do randomisation
- Base `energize` method on the `Behaviour` abstract class. Sub classes now call this method in their `applyBehaviour` method rather than the parent's `applyBehaviour` method
- `core/fromJSON` which provides a way to create Proton instances from JSON
- `fromJSON` static method to the core Proton class and all supported initializers and behaviours
- An example to illustrate how to use the `fromJSON` static method
- `types.js` file to `initializer`, `behaviour`, `renderer` and `zone` modules which export class name types as constants
- Tests to cover the new `fromJSON` functionality

### Changed

- All examples which used deprecated methods/classes
- There is no longer a single `Velocity` initializer, this class is now the base class for the three kinds of velocity initializers provided
- `math/ArraySpan` no longer takes the string `'random'` as an argument to the constructor and will no longer be able to return random colors from `getValue`
- Tests updated
- Moved `initializer` and `behaviour` tests outside of `emitter` test module into the root of the `tests` module
- Pool now throws an error if it can neither instantiate or clone the object passed
- Particles and Emitters no longer have `p`, `v`, and `a`, props, rather, these are now explicitly spelled out as `position`, `velocity` and `acceleration`
- The same goes for the `old` cache object
- All examples have been updated
- The `math/Integration` class is now gone and has been replaced by `math/integration` functions

### Removed

- All deprecated methods and classes
- `initializer/Velocity.js`
- Unused args from Emitter `createParticle` and `setupParticle` methods

## `v1.0.13` - 2018-12-11

### Added

- Unit tests covering the `emitter/Emitter` class
- Better coverage for the `behaviour/Attraction` and `behaviour/Gravity` classes

## `v1.0.12` - 2018-12-06

### Added

- Unit tests covering the `core/Pool` class
- Doc blocks for this class

## `v1.0.11` - 2018-12-03

### Added

- Unit tests fully covering the `core/Proton` class

## `v1.0.10` - 2018-12-02

### Added

- Unit tests for the `core/Particle` class
- Doc blocks for this class

### Changed

- Refactored the `Particle.reset` method and constructor

## `v1.0.9` - 2018-12-02

### Changed

- The `initialize` module is now `initializer`
- All imports / exports / tests updated
- `Behaviour` constructor refactored to add default args. Also added more doc blocks

## `v1.0.8` - 2018-12-02

### Added

- Test coverage for all particle initializers

### Changed

- The base `Initialize` class is now `Initializer`, will change the `initialize` module to `initializer` when some re-architecting is done

## `v1.0.7` - 2018-12-01

## Added

- Unit tests for the behaviour module
- Integration with coveralls
- Some esdoc doc blocks

## `v1.0.6` - 2018-11-29

### Added

- `esdoc` dev dependency as well as configuration file
- Perfectly documented `Alpha` and `Attraction` behaviour classes
- `docs/api` directory
- `behaviours/constants.js` for defaults

### Changed

- `Alpha` behaviour now has `alphaA` and `alphaB` props rather than just `a` and `b`, unit tests updated accordingly

### Fixed

- There was a bug in the `Attraction` constructor that was causing `force` to be set to `NaN`, this has been fixed

## `v1.0.5` - 2018-11-28

### Fixed

- The `customrender` example is now working. The bug was caused by a mysterious error which I'm unsure about right now. It is related to geometry mutations or assignments... I'm not sure if it's being caused by `three` or this library right now. The issue was resolved in the `Debug` module by calling `geometry.clone()` from both the `drawZone` and `drawEmitter` methods. This also resolves the issues in the `meshrender-emitter` and `helloword` examples that were exhibiting the same behaviour

### Added

- A `NOTES.md` to keep track of notes on the codebase as understanding of it improves
- Some `esdoc` compatible doc blocks to some classes and methods. There's still a tonne of work to be done here.

## `v1.0.4` - 2018-11-26

### Fixed

- The `spriterender-pointzone` example is now working. The bug with this was caused by the `utils/ColorUtil` class's `getRGB` method

### Added

- `spriterender-ghost-ball` example

## `v1.0.3` - 2018-11-24

### Fixed

- `Gravity` class was overriding a parent method when this was unnecessary, this was breaking the behaviour
- The `helloworld` example's box meshes were being mutated by the debugger util somehow, I've commented that out for now

## `v1.0.2` - 2018-11-24

### Fixed

- Particle ids will no longer have NaNs in them
- The `Rotate` class' `applyBehaviour` method was passing `this` as the first argument to the `super` method which was breaking stuff
- `Gravity` was extending `Behaviour` instead of `Force`
- `Force` was calling its prototype in the constructor rather than just `this`
- `madge` is now a dev dependency rather than a dependency
- These have resolved issues with many of the examples, but some remain

### Changed

- `examples` is now `docs` so that GitHub pages can just use this directory

## `v1.0.1` - 2018-11-24

### Changed

- Package name to `@rohandeshpande/three-proton`

## `v1.0.0` - 2018-11-24

### Added

- `three`, `uuid` dependencies
- Scripts for serving examples locally and publishing to git easily
- `tests` directory with some basic regression tests
- `.travis.yml` for travis integration
- `webpack`, `eslint`, `madge`, `mocha`, `chai` as dev dependencies

### Changed

- Entire library ported to ES6
- Build command now uses Webpack

### Removed

- `lib` directory
