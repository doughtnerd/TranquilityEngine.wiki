# Interface: OverrideEntry

Defined in: [src/engine/scene/SceneLoader.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L48)

## Properties

### active?

```ts
active?: boolean;
```

Defined in: [src/engine/scene/SceneLoader.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L52)

***

### addComponent?

```ts
addComponent?: ComponentEntry;
```

Defined in: [src/engine/scene/SceneLoader.ts:75](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L75)

***

### addNodes?

```ts
addNodes?: NodeEntry[];
```

Defined in: [src/engine/scene/SceneLoader.ts:83](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L83)

Child nodes the instance adds (ADR 0086): a flat subtree in the file's own node shape. Nodes
with no `parent` become children of the node `target` names (the instance root when empty);
the others name a parent in this list. Their ids are scoped like the prefab's own, so later
overrides can target them, and they mustn't repeat an id of the prefab.

***

### component?

```ts
component?: string;
```

Defined in: [src/engine/scene/SceneLoader.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L54)

Component id for a field override, e.g. `engine.Transform`.

***

### enabled?

```ts
enabled?: boolean;
```

Defined in: [src/engine/scene/SceneLoader.ts:60](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L60)

With `component` (and `index`) but no `field`: start that component enabled or disabled (ADR 0028).

***

### field?

```ts
field?: string;
```

Defined in: [src/engine/scene/SceneLoader.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L57)

***

### index?

```ts
index?: number;
```

Defined in: [src/engine/scene/SceneLoader.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L56)

Which component of that type, when a node has several.

***

### layer?

```ts
layer?: number;
```

Defined in: [src/engine/scene/SceneLoader.ts:69](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L69)

The node's layer, replacing the prefab's (ADR 0696).

***

### name?

```ts
name?: string;
```

Defined in: [src/engine/scene/SceneLoader.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L51)

***

### order?

```ts
order?: string[];
```

Defined in: [src/engine/scene/SceneLoader.ts:74](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L74)

The order of the node's components, as component ids (repeated for several of a type). Ones
not listed follow, in their order; listed ones that aren't there are skipped (ADR 0029).

***

### removeComponent?

```ts
removeComponent?: string;
```

Defined in: [src/engine/scene/SceneLoader.ts:76](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L76)

***

### removeNode?

```ts
removeNode?: boolean;
```

Defined in: [src/engine/scene/SceneLoader.ts:85](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L85)

True: remove the node (and its subtree) that `target` names; `target` mustn't be empty (ADR 0086).

***

### tags?

```ts
tags?: string[];
```

Defined in: [src/engine/scene/SceneLoader.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L67)

The node's tags, replacing the prefab's (ADR 0042).

***

### target?

```ts
target?: string[];
```

Defined in: [src/engine/scene/SceneLoader.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L50)

Path of node ids inside the prefab instance; empty or omitted targets the instance root.

***

### value?

```ts
value?: unknown;
```

Defined in: [src/engine/scene/SceneLoader.ts:58](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L58)

***

### worlds?

```ts
worlds?: string[];
```

Defined in: [src/engine/scene/SceneLoader.ts:65](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneLoader.ts#L65)

With `component` (and `index`) but no `field`: the tags of the Worlds that component is
created in, replacing the prefab entry's `worlds` (ADR 0033 §3, 0038). `["*"]` is every World.
