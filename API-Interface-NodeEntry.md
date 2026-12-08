# Interface: NodeEntry

Defined in: [src/engine/scene/SceneLoader.ts:88](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L88)

## Properties

### active?

```ts
active?: boolean;
```

Defined in: [src/engine/scene/SceneLoader.ts:92](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L92)

***

### componentNode?

```ts
componentNode?: boolean;
```

Defined in: [src/engine/scene/SceneLoader.ts:96](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L96)

***

### components?

```ts
components?: ComponentEntry[];
```

Defined in: [src/engine/scene/SceneLoader.ts:99](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L99)

***

### id

```ts
id: string;
```

Defined in: [src/engine/scene/SceneLoader.ts:89](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L89)

***

### layer?

```ts
layer?: number;
```

Defined in: [src/engine/scene/SceneLoader.ts:95](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L95)

Its layer (ADR 0696), 0 to 30; absent: 0, Default.

***

### name?

```ts
name?: string;
```

Defined in: [src/engine/scene/SceneLoader.ts:90](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L90)

***

### overrides?

```ts
overrides?: OverrideEntry[];
```

Defined in: [src/engine/scene/SceneLoader.ts:101](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L101)

***

### parent?

```ts
parent?: string | null;
```

Defined in: [src/engine/scene/SceneLoader.ts:91](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L91)

***

### prefab?

```ts
prefab?: string;
```

Defined in: [src/engine/scene/SceneLoader.ts:100](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L100)

***

### tags?

```ts
tags?: string[];
```

Defined in: [src/engine/scene/SceneLoader.ts:93](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L93)

***

### transform?

```ts
transform?: boolean;
```

Defined in: [src/engine/scene/SceneLoader.ts:98](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L98)

Set to false for nodes without a Transform (pure logic or grouping nodes).
