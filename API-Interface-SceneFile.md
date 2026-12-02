# Interface: SceneFile

Defined in: [src/engine/scene/SceneLoader.ts:99](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L99)

## Properties

### format

```ts
format: string;
```

Defined in: [src/engine/scene/SceneLoader.ts:100](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L100)

***

### nodes

```ts
nodes: NodeEntry[];
```

Defined in: [src/engine/scene/SceneLoader.ts:103](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L103)

***

### settings?

```ts
settings?: object;
```

Defined in: [src/engine/scene/SceneLoader.ts:102](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L102)

`preload` (ADR 0080): prefab and material files to warm up with the scene, for paths scripts compute at runtime.

#### physics?

```ts
physics?: "none" | "2d" | "3d";
```

#### preload?

```ts
preload?: string[];
```
