# Class: Text

Defined in: [src/engine/render/components.ts:347](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L347)

Screen-space text, rendered inside the canvas (ADR 0020). Positioned by `anchor` and an
`offset` in reference-resolution pixels (+x right, +y down).

Interim implementation: drawn to a canvas texture. ADR 0020 calls for pmndrs uikit; this
component keeps the same engine-facing shape so it can be re-backed without game changes.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new Text(): Text;
```

#### Returns

`Text`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### align

```ts
align: "left" | "center" | "right" = "center";
```

Defined in: [src/engine/render/components.ts:358](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L358)

***

### anchor

```ts
anchor: Anchor = "center";
```

Defined in: [src/engine/render/components.ts:356](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L356)

***

### color

```ts
color: Color = Color.white;
```

Defined in: [src/engine/render/components.ts:353](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L353)

***

### fontFamily

```ts
fontFamily: string = "system-ui, sans-serif";
```

Defined in: [src/engine/render/components.ts:351](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L351)

***

### fontSize

```ts
fontSize: number = 32;
```

Defined in: [src/engine/render/components.ts:350](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L350)

Font size in reference-resolution pixels.

***

### fontWeight

```ts
fontWeight: string = "700";
```

Defined in: [src/engine/render/components.ts:352](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L352)

***

### lineHeight

```ts
lineHeight: number = 1.2;
```

Defined in: [src/engine/render/components.ts:359](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L359)

***

### offset

```ts
offset: Vector2;
```

Defined in: [src/engine/render/components.ts:357](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L357)

***

### outlineColor

```ts
outlineColor: Color | null = null;
```

Defined in: [src/engine/render/components.ts:354](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L354)

***

### outlineWidth

```ts
outlineWidth: number = 0;
```

Defined in: [src/engine/render/components.ts:355](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L355)

***

### text

```ts
text: string = "";
```

Defined in: [src/engine/render/components.ts:348](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L348)

## Accessors

### enabled

#### Get Signature

```ts
get enabled(): boolean;
```

Defined in: [src/engine/core/Component.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L57)

##### Returns

`boolean`

#### Set Signature

```ts
set enabled(value): void;
```

Defined in: [src/engine/core/Component.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L61)

##### Parameters

###### value

`boolean`

##### Returns

`void`

#### Inherited from

[`Component`](API-Class-Component).[`enabled`](API-Class-Component#enabled)

***

### gameObject

#### Get Signature

```ts
get gameObject(): GameObject;
```

Defined in: [src/engine/core/Component.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L37)

Unity-style alias for `node`.

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`Component`](API-Class-Component).[`gameObject`](API-Class-Component#gameobject)

***

### isActiveAndEnabled

#### Get Signature

```ts
get isActiveAndEnabled(): boolean;
```

Defined in: [src/engine/core/Component.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L68)

True when enabled, the node is active in the hierarchy, and the node is in a loaded world.

##### Returns

`boolean`

#### Inherited from

[`Component`](API-Class-Component).[`isActiveAndEnabled`](API-Class-Component#isactiveandenabled)

***

### node

#### Get Signature

```ts
get node(): GameObject;
```

Defined in: [src/engine/core/Component.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L32)

The node this component is on.

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`Component`](API-Class-Component).[`node`](API-Class-Component#node)

***

### owner

#### Get Signature

```ts
get owner(): GameObject;
```

Defined in: [src/engine/core/Component.ts:45](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L45)

The node this component acts for: the node itself when attached directly, or the parent
node when this component lives on a component node (ADR 0009).

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`Component`](API-Class-Component).[`owner`](API-Class-Component#owner)

***

### time

#### Get Signature

```ts
get time(): Readonly<TimeState>;
```

Defined in: [src/engine/core/Component.ts:93](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L93)

This component's World's clock (ADR 0032): the same values as `Time`, but safe to read
outside the World's frame too (after an `await`, say).

##### Returns

`Readonly`\<[`TimeState`](API-Interface-TimeState)\>

#### Inherited from

[`Component`](API-Class-Component).[`time`](API-Class-Component#time)

***

### transform

#### Get Signature

```ts
get transform(): Transform;
```

Defined in: [src/engine/core/Component.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L51)

The Transform of the node this component is on, if it has one.

##### Returns

[`Transform`](API-Class-Transform)

#### Inherited from

[`Component`](API-Class-Component).[`transform`](API-Class-Component#transform)

***

### world

#### Get Signature

```ts
get world(): WorldHandle;
```

Defined in: [src/engine/core/Component.ts:82](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L82)

A handle on this component's World (ADR 0132): the same one `Engine.findWorld` returns. Load
a scene into it, pause, connect or destroy it: `this.world.loadScene("scenes/level2.scene.json")`.
Throws for a World no Engine owns.

##### Returns

[`WorldHandle`](API-Interface-WorldHandle)

#### Inherited from

[`Component`](API-Class-Component).[`world`](API-Class-Component#world)

## Methods

### instantiate()

```ts
instantiate(prefabPath, options?): GameObject;
```

Defined in: [src/engine/core/Component.ts:103](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L103)

Instantiate a prefab in this component's World (ADR 0034), like `GameObject.instantiate`.
Use it in code that may run after an `await`: by then the frame is over and the current World
is the Engine's default one, which may not be this component's. A `parent` from another
World throws.

#### Parameters

##### prefabPath

`string`

##### options?

[`InstantiateOptions`](API-Interface-InstantiateOptions) = `{}`

#### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`Component`](API-Class-Component).[`instantiate`](API-Class-Component#instantiate)
