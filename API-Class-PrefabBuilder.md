# Class: PrefabBuilder

Defined in: [src/engine/scene/sceneBuilder.ts:181](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L181)

## Constructors

### Constructor

```ts
new PrefabBuilder(name, configure?): PrefabBuilder;
```

Defined in: [src/engine/scene/sceneBuilder.ts:183](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L183)

#### Parameters

##### name

`string`

##### configure?

(`root`) => `unknown`

#### Returns

`PrefabBuilder`

## Methods

### toJSON()

```ts
toJSON(): SceneFile;
```

Defined in: [src/engine/scene/sceneBuilder.ts:188](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L188)

The prefab file: a scene file with one root node.

#### Returns

[`SceneFile`](API-Interface-SceneFile)
