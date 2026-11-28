# Interface: OverrideEntry

Defined in: [src/engine/scene/SceneLoader.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L42)

## Properties

### active?

```ts
active?: boolean;
```

Defined in: [src/engine/scene/SceneLoader.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L46)

***

### addComponent?

```ts
addComponent?: ComponentEntry;
```

Defined in: [src/engine/scene/SceneLoader.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L67)

***

### addNodes?

```ts
addNodes?: NodeEntry[];
```

Defined in: [src/engine/scene/SceneLoader.ts:75](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L75)

Child nodes the instance adds (ADR 0086): a flat subtree in the file's own node shape. Nodes
with no `parent` become children of the node `target` names (the instance root when empty);
the others name a parent in this list. Their ids are scoped like the prefab's own, so later
overrides can target them, and they mustn't repeat an id of the prefab.

***

### component?

```ts
component?: string;
```

Defined in: [src/engine/scene/SceneLoader.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L48)

Component id for a field override, e.g. `engine.Transform`.

***

### enabled?

```ts
enabled?: boolean;
```

Defined in: [src/engine/scene/SceneLoader.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L54)

With `component` (and `index`) but no `field`: start that component enabled or disabled (ADR 0028).

***

### field?

```ts
field?: string;
```

Defined in: [src/engine/scene/SceneLoader.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L51)

***

### index?

```ts
index?: number;
```

Defined in: [src/engine/scene/SceneLoader.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L50)

Which component of that type, when a node has several.

***

### name?

```ts
name?: string;
```

Defined in: [src/engine/scene/SceneLoader.ts:45](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L45)

***

### order?

```ts
order?: string[];
```

Defined in: [src/engine/scene/SceneLoader.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L66)

The order of the node's components, as component ids (repeated for several of a type). Ones
not listed follow, in their order; listed ones that aren't there are skipped (ADR 0029).

***

### removeComponent?

```ts
removeComponent?: string;
```

Defined in: [src/engine/scene/SceneLoader.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L68)

***

### removeNode?

```ts
removeNode?: boolean;
```

Defined in: [src/engine/scene/SceneLoader.ts:77](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L77)

True: remove the node (and its subtree) that `target` names; `target` mustn't be empty (ADR 0086).

***

### tags?

```ts
tags?: string[];
```

Defined in: [src/engine/scene/SceneLoader.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L61)

The node's tags, replacing the prefab's (ADR 0042).

***

### target?

```ts
target?: string[];
```

Defined in: [src/engine/scene/SceneLoader.ts:44](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L44)

Path of node ids inside the prefab instance; empty or omitted targets the instance root.

***

### value?

```ts
value?: unknown;
```

Defined in: [src/engine/scene/SceneLoader.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L52)

***

### worlds?

```ts
worlds?: string[];
```

Defined in: [src/engine/scene/SceneLoader.ts:59](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L59)

With `component` (and `index`) but no `field`: the tags of the Worlds that component is
created in, replacing the prefab entry's `worlds` (ADR 0033 §3, 0038). `["*"]` is every World.
