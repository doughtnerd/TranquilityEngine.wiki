# Class: Decals

Defined in: [src/plugins/decals/runtime/Decals.ts:214](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L214)

Spawned decals in the current World (see the file comment).

## Accessors

### count

#### Get Signature

```ts
get static count(): number;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:277](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L277)

How many spawned decals the current World has (fading ones included).

##### Returns

`number`

## Methods

### clear()

```ts
static clear(): void;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:272](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L272)

Remove every spawned decal in the current World at once.

#### Returns

`void`

***

### project()

```ts
static project(options): DecalHandle;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:218](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L218)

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

Defined in: [src/plugins/decals/runtime/Decals.ts:245](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L245)

Stamp a 2D decal: a sprite on a sorting layer, optionally clipped to another node's sprite.

#### Parameters

##### options

[`DecalStampOptions`](API-Interface-DecalStampOptions)

#### Returns

[`DecalHandle`](API-Interface-DecalHandle)
