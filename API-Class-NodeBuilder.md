# Class: NodeBuilder

Defined in: [src/engine/scene/sceneBuilder.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L67)

## Constructors

### Constructor

```ts
new NodeBuilder(name): NodeBuilder;
```

Defined in: [src/engine/scene/sceneBuilder.ts:79](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L79)

#### Parameters

##### name

`string`

#### Returns

`NodeBuilder`

## Properties

### name

```ts
readonly name: string;
```

Defined in: [src/engine/scene/sceneBuilder.ts:79](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L79)

## Methods

### active()

```ts
active(active): this;
```

Defined in: [src/engine/scene/sceneBuilder.ts:86](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L86)

#### Parameters

##### active

`boolean`

#### Returns

`this`

***

### child()

```ts
child(name, build?): this;
```

Defined in: [src/engine/scene/sceneBuilder.ts:118](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L118)

#### Parameters

##### name

`string`

##### build?

(`node`) => `unknown`

#### Returns

`this`

***

### component()

```ts
component(
   type, 
   data?, 
   options?
): this;
```

Defined in: [src/engine/scene/sceneBuilder.ts:109](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L109)

#### Parameters

##### type

`string`

##### data?

`Record`\<`string`, `unknown`\>

##### options?

[`NodeComponentOptions`](API-Interface-NodeComponentOptions) = `{}`

#### Returns

`this`

***

### componentNode()

```ts
componentNode(): this;
```

Defined in: [src/engine/scene/sceneBuilder.ts:100](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L100)

Mark a component-only child node (`componentNode`).

#### Returns

`this`

***

### id()

```ts
id(id): this;
```

Defined in: [src/engine/scene/sceneBuilder.ts:82](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L82)

Set a stable id instead of the generated slug.

#### Parameters

##### id

`string`

#### Returns

`this`

***

### instanceOf()

```ts
instanceOf(path, options?): this;
```

Defined in: [src/engine/scene/sceneBuilder.ts:125](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L125)

Make this node an instance of a prefab (or scene) file, with optional overrides.

#### Parameters

##### path

`string`

##### options?

[`InstanceOptions`](API-Interface-InstanceOptions) = `{}`

#### Returns

`this`

***

### layer()

```ts
layer(layer): this;
```

Defined in: [src/engine/scene/sceneBuilder.ts:95](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L95)

Put the node on a layer (ADR 0696): 0 to 30.

#### Parameters

##### layer

`number`

#### Returns

`this`

***

### noTransform()

```ts
noTransform(): this;
```

Defined in: [src/engine/scene/sceneBuilder.ts:105](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L105)

A pure logic or grouping node with no Transform.

#### Returns

`this`

***

### tags()

```ts
tags(...tags): this;
```

Defined in: [src/engine/scene/sceneBuilder.ts:90](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L90)

#### Parameters

##### tags

...`string`[]

#### Returns

`this`
