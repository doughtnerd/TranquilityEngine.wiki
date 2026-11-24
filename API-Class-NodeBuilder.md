# Class: NodeBuilder

Defined in: [src/engine/scene/sceneBuilder.ts:69](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L69)

## Constructors

### Constructor

```ts
new NodeBuilder(name): NodeBuilder;
```

Defined in: [src/engine/scene/sceneBuilder.ts:80](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L80)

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

Defined in: [src/engine/scene/sceneBuilder.ts:80](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L80)

## Methods

### active()

```ts
active(active): this;
```

Defined in: [src/engine/scene/sceneBuilder.ts:87](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L87)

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

Defined in: [src/engine/scene/sceneBuilder.ts:114](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L114)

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

Defined in: [src/engine/scene/sceneBuilder.ts:105](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L105)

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

Defined in: [src/engine/scene/sceneBuilder.ts:96](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L96)

Mark a component-only child node (`componentNode`).

#### Returns

`this`

***

### id()

```ts
id(id): this;
```

Defined in: [src/engine/scene/sceneBuilder.ts:83](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L83)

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

Defined in: [src/engine/scene/sceneBuilder.ts:121](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L121)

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

Defined in: [src/engine/scene/sceneBuilder.ts:101](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L101)

A pure logic or grouping node with no Transform.

#### Returns

`this`

***

### tags()

```ts
tags(...tags): this;
```

Defined in: [src/engine/scene/sceneBuilder.ts:91](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L91)

#### Parameters

##### tags

...`string`[]

#### Returns

`this`
