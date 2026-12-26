# Interface: NodeEntry

Defined in: [src/engine/scene/SceneLoader.ts:90](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L90)

## Properties

### active?

```ts
active?: boolean;
```

Defined in: [src/engine/scene/SceneLoader.ts:94](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L94)

***

### componentNode?

```ts
componentNode?: boolean;
```

Defined in: [src/engine/scene/SceneLoader.ts:98](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L98)

***

### components?

```ts
components?: ComponentEntry[];
```

Defined in: [src/engine/scene/SceneLoader.ts:101](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L101)

***

### id

```ts
id: string;
```

Defined in: [src/engine/scene/SceneLoader.ts:91](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L91)

***

### layer?

```ts
layer?: number;
```

Defined in: [src/engine/scene/SceneLoader.ts:97](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L97)

Its layer (ADR 0696), 0 to 30; absent: 0, Default.

***

### name?

```ts
name?: string;
```

Defined in: [src/engine/scene/SceneLoader.ts:92](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L92)

***

### overrides?

```ts
overrides?: OverrideEntry[];
```

Defined in: [src/engine/scene/SceneLoader.ts:103](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L103)

***

### parent?

```ts
parent?: string | null;
```

Defined in: [src/engine/scene/SceneLoader.ts:93](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L93)

***

### prefab?

```ts
prefab?: string;
```

Defined in: [src/engine/scene/SceneLoader.ts:102](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L102)

***

### tags?

```ts
tags?: string[];
```

Defined in: [src/engine/scene/SceneLoader.ts:95](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L95)

***

### transform?

```ts
transform?: boolean;
```

Defined in: [src/engine/scene/SceneLoader.ts:100](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L100)

Set to false for nodes without a Transform (pure logic or grouping nodes).
