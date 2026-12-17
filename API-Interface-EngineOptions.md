# Interface: EngineOptions

Defined in: [src/engine/boot/Engine.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/boot/Engine.ts#L28)

## Properties

### assets?

```ts
assets?: AssetSource | AssetSource[];
```

Defined in: [src/engine/boot/Engine.ts:35](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/boot/Engine.ts#L35)

Asset sources, e.g. `Assets.fromGlob(import.meta.glob("./**/*.png", { eager: true, import: "default" }))`.
Registered while the Engine lives; `dispose()` removes them (ADR 0319).

***

### bootstrap?

```ts
bootstrap?: 
  | BootstrapSetting
  | Bootstrap;
```

Defined in: [src/engine/boot/Engine.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/boot/Engine.ts#L67)

Which Worlds to create (ADR 0032): a declarative config or a code bootstrap. Default: the
project's `bootstrap` setting, else the default bootstrap (one World).

***

### container?

```ts
container?: HTMLElement;
```

Defined in: [src/engine/boot/Engine.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/boot/Engine.ts#L37)

Element the canvas is placed in. Omit (or pass `headless: true`) to run without rendering.

***

### headless?

```ts
headless?: boolean;
```

Defined in: [src/engine/boot/Engine.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/boot/Engine.ts#L38)

***

### kind?

```ts
kind?: WorldKind;
```

Defined in: [src/engine/boot/Engine.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/boot/Engine.ts#L56)

"runtime" for games (default); "editor" for the scene editor's Editor World (ADR 0016, 0022).
Without a `bootstrap` option, an editor (or server) Engine gets that one World and ignores the
project's bootstrap.

***

### loadScript?

```ts
loadScript?: (path) => Promise<Bootstrap>;
```

Defined in: [src/engine/boot/Engine.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/boot/Engine.ts#L73)

Imports a code bootstrap's script (`"bootstrap": "scripts/Bootstrap.ts"`) and returns its
`bootstrap` export. The editor passes its script loader (ADR 0030); games import the function
and pass it as `bootstrap` instead.

#### Parameters

##### path

`string`

#### Returns

`Promise`\<[`Bootstrap`](API-Type-Bootstrap)\>

***

### project?

```ts
project?: ProjectSettingsInput;
```

Defined in: [src/engine/boot/Engine.ts:30](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/boot/Engine.ts#L30)

Project settings (usually the game's `project.json`).

***

### quality?

```ts
quality?: "player" | "keep";
```

Defined in: [src/engine/boot/Engine.ts:62](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/boot/Engine.ts#L62)

Graphics quality (ADR 0050, 0055): `"player"` (default) activates the player's saved tier, or
detects one when the project allows it; `"keep"` leaves the active tier alone (the editor's
Play mode, so its previewed tier stays).

***

### storage?

```ts
storage?: StorageBackend;
```

Defined in: [src/engine/boot/Engine.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/boot/Engine.ts#L50)

Storage backend for saves/settings (ADR 0024). Defaults to files under Tauri, IndexedDB in browsers, memory when headless.
