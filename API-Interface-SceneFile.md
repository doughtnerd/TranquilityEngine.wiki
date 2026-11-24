# Interface: SceneFile

Defined in: [src/engine/scene/SceneLoader.ts:93](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L93)

## Properties

### format

```ts
format: string;
```

Defined in: [src/engine/scene/SceneLoader.ts:94](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L94)

***

### nodes

```ts
nodes: NodeEntry[];
```

Defined in: [src/engine/scene/SceneLoader.ts:97](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L97)

***

### settings?

```ts
settings?: object;
```

Defined in: [src/engine/scene/SceneLoader.ts:96](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L96)

`preload` (ADR 0080): prefab and material files to warm up with the scene, for paths scripts compute at runtime.

#### physics?

```ts
physics?: "none" | "3d" | "2d";
```

#### preload?

```ts
preload?: string[];
```
