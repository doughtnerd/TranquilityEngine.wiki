# Interface: SceneFile

Defined in: [src/engine/scene/SceneLoader.ts:97](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L97)

## Properties

### format

```ts
format: string;
```

Defined in: [src/engine/scene/SceneLoader.ts:98](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L98)

***

### nodes

```ts
nodes: NodeEntry[];
```

Defined in: [src/engine/scene/SceneLoader.ts:101](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L101)

***

### settings?

```ts
settings?: object;
```

Defined in: [src/engine/scene/SceneLoader.ts:100](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L100)

`preload` (ADR 0080): prefab and material files to warm up with the scene, for paths scripts compute at runtime.

#### physics?

```ts
physics?: "none" | "2d" | "3d";
```

#### preload?

```ts
preload?: string[];
```
