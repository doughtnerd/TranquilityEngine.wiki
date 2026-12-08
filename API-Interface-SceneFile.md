# Interface: SceneFile

Defined in: [src/engine/scene/SceneLoader.ts:104](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L104)

## Properties

### format

```ts
format: string;
```

Defined in: [src/engine/scene/SceneLoader.ts:105](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L105)

***

### nodes

```ts
nodes: NodeEntry[];
```

Defined in: [src/engine/scene/SceneLoader.ts:111](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L111)

***

### settings?

```ts
settings?: object;
```

Defined in: [src/engine/scene/SceneLoader.ts:110](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L110)

`preload` (ADR 0080): prefab and material files to warm up with the scene, for paths scripts compute at runtime.
`lightmapping` (ADR 0690 §5): the lightmap bake's settings, read leniently by `render/lightmaps/settings.ts`.

#### lightmapping?

```ts
lightmapping?: Record<string, unknown>;
```

#### physics?

```ts
physics?: "none" | "2d" | "3d";
```

#### preload?

```ts
preload?: string[];
```
