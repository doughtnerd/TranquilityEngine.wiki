# Interface: ThirdPartyManifest

Defined in: [src/plugins/thirdParty.ts:35](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/thirdParty.ts#L35)

A third-party plugin's `plugin.json` (ADR 0139).

## Extends

- [`PluginManifest`](API-Interface-PluginManifest)

## Properties

### animationNodes?

```ts
readonly animationNodes?: readonly AnimationNodeModuleDecl[];
```

Defined in: [src/plugins/thirdParty.ts:53](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/thirdParty.ts#L53)

ADR 0370 "Third-party graph and rig nodes" (T45t): animation graph and rig nodes as sandboxed wasm modules
(`[{ "module": "nodes/sway.wasm", "budget": 200000 }]`), read without running plugin code. Parsed leniently: a bad
entry is dropped and a bad budget takes the default, each with a line in the plugin's `warnings`.

***

### assetKinds?

```ts
readonly assetKinds?: readonly PluginAssetKind[];
```

Defined in: [src/plugins/thirdParty.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/thirdParty.ts#L42)

***

### audio?

```ts
readonly audio?: PluginAudio;
```

Defined in: [src/plugins/thirdParty.ts:47](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/thirdParty.ts#L47)

ADR 0352 §3: DSP effects as sandboxed wasm modules, read without running plugin code. With it, `runtime` and
`editor` are optional: a DSP-only plugin runs no JavaScript.

***

### componentCategories?

```ts
readonly componentCategories?: Readonly<Record<string, readonly string[]>>;
```

Defined in: [src/plugins/manifest.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/manifest.ts#L26)

The Add Component menu's submenu for the Components this plugin registers (ADR 0447): submenu label → Component
type ids, e.g. `{ Rendering: ["engine.CameraShake"] }`. The engine's submenus ("Rendering", "Physics 2D",
"Physics 3D", "Navigation", "Audio", "UI", "Animation", "Networking", "Input") keep their order; a new label adds a
submenu after them. A Component left out lands in "Other". Read by the editor only, never runs code.

#### Inherited from

[`PluginManifest`](API-Interface-PluginManifest).[`componentCategories`](API-Interface-PluginManifest#componentcategories)

***

### dependencies?

```ts
readonly dependencies?: Readonly<Record<string, string>>;
```

Defined in: [src/plugins/manifest.ts:11](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/manifest.ts#L11)

Plugin names this one needs, with version ranges (first-party plugins: the engine's version).

#### Inherited from

[`PluginManifest`](API-Interface-PluginManifest).[`dependencies`](API-Interface-PluginManifest#dependencies)

***

### description?

```ts
readonly description?: string;
```

Defined in: [src/plugins/manifest.ts:9](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/manifest.ts#L9)

One sentence for the Plugins category.

#### Inherited from

[`PluginManifest`](API-Interface-PluginManifest).[`description`](API-Interface-PluginManifest#description)

***

### editor?

```ts
readonly editor?: string;
```

Defined in: [src/plugins/thirdParty.ts:41](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/thirdParty.ts#L41)

The editor half's entry, relative to the plugin folder (or package). Inside `editor/` for a project plugin.

***

### name

```ts
readonly name: string;
```

Defined in: [src/plugins/manifest.ts:4](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/manifest.ts#L4)

Unique, e.g. "myco.sky".

#### Inherited from

[`PluginManifest`](API-Interface-PluginManifest).[`name`](API-Interface-PluginManifest#name)

***

### optionalDependencies?

```ts
readonly optionalDependencies?: Readonly<Record<string, string>>;
```

Defined in: [src/plugins/manifest.ts:17](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/manifest.ts#L17)

Plugins this one works with when they are on, with version ranges (ADR 0374). Same shape as `dependencies`, but a
missing, disabled, failed or out-of-range one never blocks the plugin: it activates without it, and reads
`ctx.plugins.isActive(name)` to register its integration code. When one comes or goes the plugin activates again.

#### Inherited from

[`PluginManifest`](API-Interface-PluginManifest).[`optionalDependencies`](API-Interface-PluginManifest#optionaldependencies)

***

### runtime?

```ts
readonly runtime?: string;
```

Defined in: [src/plugins/thirdParty.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/thirdParty.ts#L39)

The runtime half's entry, relative to the plugin folder (or package). Outside `editor/` for a project plugin.

***

### sdk

```ts
readonly sdk: string;
```

Defined in: [src/plugins/thirdParty.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/thirdParty.ts#L37)

The Myco SDK versions it works with: a semver range ("^1.0.0").

***

### server?

```ts
readonly server?: boolean;
```

Defined in: [src/plugins/manifest.ts:19](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/manifest.ts#L19)

False for a runtime half the dedicated server skips (drawing only). Default true.

#### Inherited from

[`PluginManifest`](API-Interface-PluginManifest).[`server`](API-Interface-PluginManifest#server)

***

### title?

```ts
readonly title?: string;
```

Defined in: [src/plugins/manifest.ts:7](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/manifest.ts#L7)

Shown in the Project settings' Plugins category and in messages. Falls back to `name`.

#### Inherited from

[`PluginManifest`](API-Interface-PluginManifest).[`title`](API-Interface-PluginManifest#title)

***

### version

```ts
readonly version: string;
```

Defined in: [src/plugins/manifest.ts:5](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/manifest.ts#L5)

#### Inherited from

[`PluginManifest`](API-Interface-PluginManifest).[`version`](API-Interface-PluginManifest#version)
