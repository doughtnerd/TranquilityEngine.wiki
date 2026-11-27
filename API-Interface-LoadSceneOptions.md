# Interface: LoadSceneOptions

Defined in: [src/engine/scene/SceneManager.ts:12](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneManager.ts#L12)

## Properties

### additive?

```ts
additive?: boolean;
```

Defined in: [src/engine/scene/SceneManager.ts:14](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneManager.ts#L14)

Keep already-loaded scene nodes instead of replacing them (ADR 0016).

***

### onProgress?

```ts
onProgress?: (progress) => void;
```

Defined in: [src/engine/scene/SceneManager.ts:16](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneManager.ts#L16)

Called with 0..1 while assets preload.

#### Parameters

##### progress

`number`

#### Returns

`void`
