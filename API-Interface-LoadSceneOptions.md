# Interface: LoadSceneOptions

Defined in: [src/engine/scene/SceneManager.ts:13](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneManager.ts#L13)

## Properties

### additive?

```ts
additive?: boolean;
```

Defined in: [src/engine/scene/SceneManager.ts:15](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneManager.ts#L15)

Keep already-loaded scene nodes instead of replacing them (ADR 0016).

***

### onProgress?

```ts
onProgress?: (progress) => void;
```

Defined in: [src/engine/scene/SceneManager.ts:17](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneManager.ts#L17)

Called with 0..1 while assets preload.

#### Parameters

##### progress

`number`

#### Returns

`void`
