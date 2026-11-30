# Class: Decals

Defined in: [src/plugins/decals/runtime/Decals.ts:224](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L224)

Spawned decals in the current World (see the file comment).

## Accessors

### count

#### Get Signature

```ts
get static count(): number;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:287](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L287)

How many spawned decals the current World has (fading ones included).

##### Returns

`number`

## Methods

### clear()

```ts
static clear(): void;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:282](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L282)

Remove every spawned decal in the current World at once.

#### Returns

`void`

***

### project()

```ts
static project(options): DecalHandle;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:228](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L228)

Place a 3D decal: a box projecting along its +Z onto the opaque surfaces inside it.

#### Parameters

##### options

[`DecalProjectOptions`](API-Interface-DecalProjectOptions)

#### Returns

[`DecalHandle`](API-Interface-DecalHandle)

***

### stamp()

```ts
static stamp(options): DecalHandle;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:255](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L255)

Stamp a 2D decal: a sprite on a sorting layer, optionally clipped to another node's sprite.

#### Parameters

##### options

[`DecalStampOptions`](API-Interface-DecalStampOptions)

#### Returns

[`DecalHandle`](API-Interface-DecalHandle)
