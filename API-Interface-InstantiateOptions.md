# Interface: InstantiateOptions

Defined in: [src/engine/core/GameObject.ts:16](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L16)

## Properties

### name?

```ts
name?: string;
```

Defined in: [src/engine/core/GameObject.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L23)

***

### parent?

```ts
parent?: GameObject | null;
```

Defined in: [src/engine/core/GameObject.ts:18](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L18)

Parent node. Defaults to the active scene node (or the World root if no scene is loaded).

***

### position?

```ts
position?: Vec3Input;
```

Defined in: [src/engine/core/GameObject.ts:20](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L20)

Local position of the new node's root.

***

### rotation2D?

```ts
rotation2D?: number;
```

Defined in: [src/engine/core/GameObject.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L22)

Local Z rotation in radians.
