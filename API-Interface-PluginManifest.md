# Interface: PluginManifest

Defined in: [src/plugins/manifest.ts:2](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/manifest.ts#L2)

## Extended by

- [`ThirdPartyManifest`](API-Interface-ThirdPartyManifest)

## Properties

### componentCategories?

```ts
readonly componentCategories?: Readonly<Record<string, readonly string[]>>;
```

Defined in: [src/plugins/manifest.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/manifest.ts#L26)

The Add Component menu's submenu for the Components this plugin registers (ADR 0447): submenu label → Component
type ids, e.g. `{ Rendering: ["engine.CameraShake"] }`. The engine's submenus ("Rendering", "Physics 2D",
"Physics 3D", "Navigation", "Audio", "UI", "Animation", "Networking", "Input") keep their order; a new label adds a
submenu after them. A Component left out lands in "Other". Read by the editor only, never runs code.

***

### dependencies?

```ts
readonly dependencies?: Readonly<Record<string, string>>;
```

Defined in: [src/plugins/manifest.ts:11](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/manifest.ts#L11)

Plugin names this one needs, with version ranges (first-party plugins: the engine's version).

***

### description?

```ts
readonly description?: string;
```

Defined in: [src/plugins/manifest.ts:9](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/manifest.ts#L9)

One sentence for the Plugins category.

***

### name

```ts
readonly name: string;
```

Defined in: [src/plugins/manifest.ts:4](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/manifest.ts#L4)

Unique, e.g. "myco.sky".

***

### optionalDependencies?

```ts
readonly optionalDependencies?: Readonly<Record<string, string>>;
```

Defined in: [src/plugins/manifest.ts:17](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/manifest.ts#L17)

Plugins this one works with when they are on, with version ranges (ADR 0374). Same shape as `dependencies`, but a
missing, disabled, failed or out-of-range one never blocks the plugin: it activates without it, and reads
`ctx.plugins.isActive(name)` to register its integration code. When one comes or goes the plugin activates again.

***

### server?

```ts
readonly server?: boolean;
```

Defined in: [src/plugins/manifest.ts:19](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/manifest.ts#L19)

False for a runtime half the dedicated server skips (drawing only). Default true.

***

### title?

```ts
readonly title?: string;
```

Defined in: [src/plugins/manifest.ts:7](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/manifest.ts#L7)

Shown in the Project settings' Plugins category and in messages. Falls back to `name`.

***

### version

```ts
readonly version: string;
```

Defined in: [src/plugins/manifest.ts:5](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/manifest.ts#L5)
