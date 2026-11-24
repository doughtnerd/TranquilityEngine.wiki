# Class: Navigation

Defined in: [src/plugins/navigation/runtime/Navigation.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/Navigation.ts#L52)

## Constructors

### Constructor

```ts
new Navigation(): Navigation;
```

#### Returns

`Navigation`

## Accessors

### debug

#### Get Signature

```ts
get static debug(): NavDebugSettings;
```

Defined in: [src/plugins/navigation/runtime/Navigation.ts:92](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/Navigation.ts#L92)

What the navigation debug drawing shows in this World (toggle fields; drawing reads them).

##### Returns

[`NavDebugSettings`](API-Interface-NavDebugSettings)

***

### isReady

#### Get Signature

```ts
get static isReady(): boolean;
```

Defined in: [src/plugins/navigation/runtime/Navigation.ts:87](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/Navigation.ts#L87)

True once this World's navigation has loaded.

##### Returns

`boolean`

***

### loadedChunks

#### Get Signature

```ts
get static loadedChunks(): string[];
```

Defined in: [src/plugins/navigation/runtime/Navigation.ts:82](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/Navigation.ts#L82)

The ids of the chunks loaded in this World.

##### Returns

`string`[]

## Methods

### findPath()

```ts
static findPath(
   from, 
   to, 
   agentType?
): NavPathResult;
```

Defined in: [src/plugins/navigation/runtime/Navigation.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/Navigation.ts#L54)

A path from `from` to `to` for an agent type: walking, flying or hybrid by the type's abilities.

#### Parameters

##### from

[`Vec3Input`](API-Type-Vec3Input)

##### to

[`Vec3Input`](API-Type-Vec3Input)

##### agentType?

`string` = `""`

#### Returns

[`NavPathResult`](API-Interface-NavPathResult)

***

### isReachable()

```ts
static isReachable(
   from, 
   to, 
   agentType?
): boolean;
```

Defined in: [src/plugins/navigation/runtime/Navigation.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/Navigation.ts#L66)

True if an agent of the type can get from `from` to `to`.

#### Parameters

##### from

[`Vec3Input`](API-Type-Vec3Input)

##### to

[`Vec3Input`](API-Type-Vec3Input)

##### agentType?

`string` = `""`

#### Returns

`boolean`

***

### nearestPoint()

```ts
static nearestPoint(
   point, 
   agentType?, 
   maxDistance?
): NavNearestPoint | null;
```

Defined in: [src/plugins/navigation/runtime/Navigation.ts:60](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/Navigation.ts#L60)

The nearest walkable point (or free air, for fly-only types) within `maxDistance`; null if none.

#### Parameters

##### point

[`Vec3Input`](API-Type-Vec3Input)

##### agentType?

`string` = `""`

##### maxDistance?

`number` = `2`

#### Returns

[`NavNearestPoint`](API-Interface-NavNearestPoint) \| `null`

***

### raycast()

```ts
static raycast(
   from, 
   to, 
   agentType?
): NavRaycastHit | null;
```

Defined in: [src/plugins/navigation/runtime/Navigation.ts:71](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/Navigation.ts#L71)

Walks the navmesh surface from `from` towards `to`; null if `from` isn't on the navmesh.

#### Parameters

##### from

[`Vec3Input`](API-Type-Vec3Input)

##### to

[`Vec3Input`](API-Type-Vec3Input)

##### agentType?

`string` = `""`

#### Returns

[`NavRaycastHit`](API-Interface-NavRaycastHit) \| `null`

***

### setAreaCost()

```ts
static setAreaCost(area, cost): void;
```

Defined in: [src/plugins/navigation/runtime/Navigation.ts:77](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/Navigation.ts#L77)

This World's cost for an area (over its default, under agents' own `areaCosts`), or `"excluded"`.

#### Parameters

##### area

`string`

##### cost

`number` \| `"excluded"`

#### Returns

`void`
