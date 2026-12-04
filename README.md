# spinek

TypeScript port of the **Spine 4.3** runtime, with a standalone core, WebGL and Canvas 2D renderers, and native [ek3d](https://github.com/eliasku/ek3d) integration. Loads Spine Editor 4.3 JSON and binary exports with texture atlases. No Three.js dependency.

## Installation

```sh
pnpm add spinek
```

spinek ships TypeScript source. Use a bundler that processes TypeScript dependencies.
The core, WebGL and Canvas 2D modules do not need ek3d. For `spinek/ek3d/*`, install both packages:

```sh
pnpm add spinek ek3d
```

## Usage

Import individual modules without a file extension. There is no root entry point or barrel export:

```ts
import { AnimationState } from "spinek/core/AnimationState";
import { SkeletonJson } from "spinek/core/SkeletonJson";
import { SkeletonBinary } from "spinek/core/SkeletonBinary";
import { SceneRenderer } from "spinek/webgl/SceneRenderer";
import { SkeletonRenderer } from "spinek/canvas/SkeletonRenderer";
```

See the complete examples for asset loading, animation updates, rendering and resource disposal:

| Renderer  | Example                           | Notes                                                                                                                      |
| --------- | --------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| WebGL     | [webgl.ts](./examples/webgl.ts)   | Binary skeleton, GPU batching, two-color tint and clipping.                                                                |
| Canvas 2D | [canvas.ts](./examples/canvas.ts) | JSON skeleton. Set `renderer.triangleRendering = true` for meshes and clipping; the default image mode only draws regions. |
| ek3d      | [ek3d.ts](./examples/ek3d.ts)     | JSON skeleton rendered by `SkeletonMesh` in an ek3d scene. Import it from `spinek/ek3d/SkeletonMesh`.                      |

- Canvas does not support RGB or two-color tint. Blending on transparent backgrounds can differ from WebGL.
- Animation update deltas are in seconds.
- Enums are `const enum`: use `Enum.Member`, not runtime reflection such as `Object.values(Enum)`.
- Core skeleton and animation logic works without a DOM. The examples and browser asset loaders require a browser.

## Run the examples

Requires Node.js `^22.22.2 || ^24.15.0 || >=26.0.0` and pnpm 12.23.0. The Vite+ version is pinned in `package.json`. In the repository directory:

```sh
pnpm install --frozen-lockfile
pnpm run dev
```

Open the local URL printed by the dev server. The landing page links to all three examples, with animation selection and pause/resume controls.

```sh
pnpm run build    # Build the static example site into dist/
pnpm run preview  # Serve the built site
pnpm run check    # Lint and type checking
pnpm run verify   # Checks, tests and example site build
```

The npm package does not include the examples or their assets; use the repository to run them.

Formatting remains a separate `pnpm run format:check` command; the existing source formatting baseline is not clean.

TypeScript configurations live in `tools/`: `tsconfig.base.json` provides shared options; `tsconfig.test.json`, `tsconfig.node.json`, and `tsconfig.lib.json` cover Vitest tests, Node.js scripts/configs, and browser library sources/examples. The root `tsconfig.json` only lists project references. `pnpm run typecheck` runs `tsc -b`, with build metadata stored in `node_modules/.cache/`.

Vite explicitly uses `tools/tsconfig.lib.json`. Its `ES2025.Float16` types support ek3d's optional `Float16Array` usage without exposing Node.js globals to browser code; the compilation target remains ES2022.

## Releases

Push the release notes on the default branch and run `pnpm run release` from a clean checkout.
It pushes the annotated `v<version>` tag, then updates `package.json` and `CHANGELOG.md` in a local `next version` patch commit. Push that commit separately.

Before the first tag, create the GitHub environment `npm` and allow only deployment tags matching `v*`. Restrict who can create or move release tags.
In [npm Trusted Publishing](https://docs.npmjs.com/trusted-publishers/), authorize `eliasku/spinek`, workflow file `publish.yml`, environment `npm`, with direct `npm publish` allowed. No npm write token is needed.
The tag workflow type-checks, tests, and builds before publishing the packed artifact. If publishing fails due to configuration, fix it and rerun the tagged workflow rather than moving the tag.

## Upstream

The port was checked against the Spine 4.3 TypeScript runtimes (4.3.13) at [`d913caab6`](https://github.com/EsotericSoftware/spine-runtimes/commit/d913caab6ead0a4c9165548bb9dfa4bd35cdd331).
Use `upstream/spine-runtimes/spine-ts/` as the local reference. The checkout is ignored by Git and is not needed to build spinek.

Compare `spine-core`, `spine-canvas`, and `spine-webgl` with the corresponding directories in `src/`. Use `spine-threejs` only as a behavioral reference for the native `src/ek3d` adapter.

## License

The runtime and bundled Spineboy example assets are covered by the [Spine Runtimes License Agreement](./LICENSE). See it for Spine Editor licensing requirements and redistribution obligations. The example asset license is also included in [public/assets/LICENSE](./public/assets/LICENSE).
