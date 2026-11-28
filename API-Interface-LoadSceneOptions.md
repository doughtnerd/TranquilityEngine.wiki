# Interface: LoadSceneOptions

Defined in: [src/engine/scene/SceneManager.ts:14](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneManager.ts#L14)

## Properties

### additive?

```ts
additive?: boolean;
```

Defined in: [src/engine/scene/SceneManager.ts:16](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneManager.ts#L16)

Keep already-loaded scene nodes instead of replacing them (ADR 0016).

***

### onProgress?

```ts
onProgress?: (progress) => void;
```

Defined in: [src/engine/scene/SceneManager.ts:18](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneManager.ts#L18)

Called with 0..1 while assets preload.

#### Parameters

##### progress

`number`

#### Returns

`void`
