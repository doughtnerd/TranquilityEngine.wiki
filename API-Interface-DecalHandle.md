# Interface: DecalHandle

Defined in: [src/plugins/decals/runtime/Decals.ts:17](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L17)

A spawned decal.

## Properties

### alive

```ts
readonly alive: boolean;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:19](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L19)

False once it has gone: faded out, removed, its parent destroyed, or pushed out by newer decals.

***

### opacity

```ts
opacity: number;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:21](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L21)

0 to 1: how strongly it shows; set it to fade a decal by hand.

## Methods

### remove()

```ts
remove(fadeOut?): void;
```

Defined in: [src/plugins/decals/runtime/Decals.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/decals/runtime/Decals.ts#L23)

Fade it out over `fadeOut` seconds (default: its own `fadeOut`), then remove it; 0 removes it now.

#### Parameters

##### fadeOut?

`number`

#### Returns

`void`
