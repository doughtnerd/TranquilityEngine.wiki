# Class: SceneBuilder

Defined in: [src/engine/scene/sceneBuilder.ts:152](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L152)

## Constructors

### Constructor

```ts
new SceneBuilder(name): SceneBuilder;
```

Defined in: [src/engine/scene/sceneBuilder.ts:157](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L157)

#### Parameters

##### name

`string`

A label for your own use; scene files don't store a name (it comes from the file path).

#### Returns

`SceneBuilder`

## Properties

### name

```ts
readonly name: string;
```

Defined in: [src/engine/scene/sceneBuilder.ts:157](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L157)

A label for your own use; scene files don't store a name (it comes from the file path).

## Methods

### node()

```ts
node(name, build?): this;
```

Defined in: [src/engine/scene/sceneBuilder.ts:164](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L164)

Add a top-level node.

#### Parameters

##### name

`string`

##### build?

(`node`) => `unknown`

#### Returns

`this`

***

### settings()

```ts
settings(settings): this;
```

Defined in: [src/engine/scene/sceneBuilder.ts:159](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L159)

#### Parameters

##### settings

###### physics?

`"none"` \| `"2d"` \| `"3d"`

###### preload?

`string`[]

#### Returns

`this`

***

### toJSON()

```ts
toJSON(): SceneFile;
```

Defined in: [src/engine/scene/sceneBuilder.ts:171](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L171)

The scene file, ready for `JSON.stringify` or the loader. A fresh copy on every call.

#### Returns

[`SceneFile`](API-Interface-SceneFile)
