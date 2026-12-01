# Interface: LoadSceneOptions

Defined in: [src/engine/scene/SceneManager.ts:17](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneManager.ts#L17)

## Properties

### additive?

```ts
additive?: boolean;
```

Defined in: [src/engine/scene/SceneManager.ts:19](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneManager.ts#L19)

Keep already-loaded scene nodes instead of replacing them (ADR 0016).

***

### hold?

```ts
hold?: boolean;
```

Defined in: [src/engine/scene/SceneManager.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneManager.ts#L23)

ADR 0615: enter `held` at the swap instead of going on playing (replacing loads only; not on server Worlds).

***

### onProgress?

```ts
onProgress?: LoadProgressCallback;
```

Defined in: [src/engine/scene/SceneManager.ts:21](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneManager.ts#L21)

Called with 0..1 over the load, and the phase it's in (ADR 0616).

***

### signal?

```ts
signal?: AbortSignal;
```

Defined in: [src/engine/scene/SceneManager.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/SceneManager.ts#L25)

ADR 0615: aborting it before the swap rejects the load with an `AbortError` and leaves the old scene in place.
