# Interface: InstantiateOptions

Defined in: [src/engine/core/GameObject.ts:15](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L15)

## Properties

### name?

```ts
name?: string;
```

Defined in: [src/engine/core/GameObject.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L22)

***

### parent?

```ts
parent?: GameObject | null;
```

Defined in: [src/engine/core/GameObject.ts:17](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L17)

Parent node. Defaults to the active scene node (or the World root if no scene is loaded).

***

### position?

```ts
position?: Vec3Input;
```

Defined in: [src/engine/core/GameObject.ts:19](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L19)

Local position of the new node's root.

***

### rotation2D?

```ts
rotation2D?: number;
```

Defined in: [src/engine/core/GameObject.ts:21](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L21)

Local Z rotation in radians.
