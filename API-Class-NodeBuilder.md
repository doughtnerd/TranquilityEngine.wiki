# Class: NodeBuilder

Defined in: [src/engine/scene/sceneBuilder.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L67)

## Constructors

### Constructor

```ts
new NodeBuilder(name): NodeBuilder;
```

Defined in: [src/engine/scene/sceneBuilder.ts:78](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L78)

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

Defined in: [src/engine/scene/sceneBuilder.ts:78](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L78)

## Methods

### active()

```ts
active(active): this;
```

Defined in: [src/engine/scene/sceneBuilder.ts:85](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L85)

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

Defined in: [src/engine/scene/sceneBuilder.ts:112](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L112)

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

Defined in: [src/engine/scene/sceneBuilder.ts:103](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L103)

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

Defined in: [src/engine/scene/sceneBuilder.ts:94](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L94)

Mark a component-only child node (`componentNode`).

#### Returns

`this`

***

### id()

```ts
id(id): this;
```

Defined in: [src/engine/scene/sceneBuilder.ts:81](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L81)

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

Defined in: [src/engine/scene/sceneBuilder.ts:119](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L119)

Make this node an instance of a prefab (or scene) file, with optional overrides.

#### Parameters

##### path

`string`

##### options?

[`InstanceOptions`](API-Interface-InstanceOptions) = `{}`

#### Returns

`this`

***

### noTransform()

```ts
noTransform(): this;
```

Defined in: [src/engine/scene/sceneBuilder.ts:99](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L99)

A pure logic or grouping node with no Transform.

#### Returns

`this`

***

### tags()

```ts
tags(...tags): this;
```

Defined in: [src/engine/scene/sceneBuilder.ts:89](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L89)

#### Parameters

##### tags

...`string`[]

#### Returns

`this`
