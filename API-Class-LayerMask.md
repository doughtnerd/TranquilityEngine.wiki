# Class: LayerMask

Defined in: [src/engine/core/layers.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layers.ts#L50)

Unity's `LayerMask` helpers over the current World's layer table (`render.layers`). Masks are plain numbers, as
`Camera.cullingMask` and `Light.cullingMask` hold them.

## Constructors

### Constructor

```ts
new LayerMask(): LayerMask;
```

#### Returns

`LayerMask`

## Properties

### everything

```ts
readonly static everything: -1 = EVERYTHING;
```

Defined in: [src/engine/core/layers.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layers.ts#L52)

Every layer.

***

### nothing

```ts
readonly static nothing: 0 = 0;
```

Defined in: [src/engine/core/layers.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layers.ts#L54)

No layer.

## Methods

### contains()

```ts
static contains(mask, layer): boolean;
```

Defined in: [src/engine/core/layers.ts:72](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layers.ts#L72)

Whether `mask` includes layer `layer`.

#### Parameters

##### mask

`number`

##### layer

`number`

#### Returns

`boolean`

***

### getMask()

```ts
static getMask(...names): number;
```

Defined in: [src/engine/core/layers.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layers.ts#L57)

The mask of the named layers (`LayerMask.getMask("Water", "UI")`); unknown names add nothing.

#### Parameters

##### names

...`string`[]

#### Returns

`number`

***

### layerToName()

```ts
static layerToName(layer): string;
```

Defined in: [src/engine/core/layers.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layers.ts#L67)

The name of layer `layer`, or "" when it's unnamed or not a layer.

#### Parameters

##### layer

`number`

#### Returns

`string`

***

### nameToLayer()

```ts
static nameToLayer(name): number;
```

Defined in: [src/engine/core/layers.ts:62](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layers.ts#L62)

The number of the layer named `name`, or -1 when the project has none of that name.

#### Parameters

##### name

`string`

#### Returns

`number`
