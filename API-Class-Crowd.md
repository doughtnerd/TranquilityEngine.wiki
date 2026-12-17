# Class: Crowd

Defined in: [src/plugins/crowds/runtime/Crowd.ts:15](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/crowds/runtime/Crowd.ts#L15)

Base class for everything attached to a node: built-in engine components and user
GameBehaviors (ADR 0007, 0009). Instances are created by the engine
(`node.addBehavior(Type)` or scene loading), never with `new` by game code.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new Crowd(): Crowd;
```

#### Returns

`Crowd`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### capacity

```ts
capacity: number = 5000;
```

Defined in: [src/plugins/crowds/runtime/Crowd.ts:21](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/crowds/runtime/Crowd.ts#L21)

***

### density

```ts
density: number = 1;
```

Defined in: [src/plugins/crowds/runtime/Crowd.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/crowds/runtime/Crowd.ts#L25)

***

### heroPrefab

```ts
heroPrefab: string = "";
```

Defined in: [src/plugins/crowds/runtime/Crowd.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/crowds/runtime/Crowd.ts#L29)

***

### lanes

```ts
lanes: string = "";
```

Defined in: [src/plugins/crowds/runtime/Crowd.ts:19](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/crowds/runtime/Crowd.ts#L19)

***

### range

```ts
range: number = 256;
```

Defined in: [src/plugins/crowds/runtime/Crowd.ts:27](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/crowds/runtime/Crowd.ts#L27)

***

### seed

```ts
seed: number = 1;
```

Defined in: [src/plugins/crowds/runtime/Crowd.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/crowds/runtime/Crowd.ts#L23)

***

### set

```ts
set: string = "";
```

Defined in: [src/plugins/crowds/runtime/Crowd.ts:17](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/crowds/runtime/Crowd.ts#L17)

## Accessors

### count

#### Get Signature

```ts
get count(): number;
```

Defined in: [src/plugins/crowds/runtime/Crowd.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/crowds/runtime/Crowd.ts#L40)

Live agents, promoted ones included.

##### Returns

`number`

***

### enabled

#### Get Signature

```ts
get enabled(): boolean;
```

Defined in: [src/engine/core/Component.ts:63](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L63)

##### Returns

`boolean`

#### Set Signature

```ts
set enabled(value): void;
```

Defined in: [src/engine/core/Component.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L67)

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

Defined in: [src/engine/core/Component.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L43)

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

Defined in: [src/engine/core/Component.ts:74](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L74)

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

Defined in: [src/engine/core/Component.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L38)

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

Defined in: [src/engine/core/Component.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L51)

The node this component acts for: the node itself when attached directly, or the parent
node when this component lives on a component node (ADR 0009).

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`Component`](API-Class-Component).[`owner`](API-Class-Component#owner)

***

### running

#### Get Signature

```ts
get running(): boolean;
```

Defined in: [src/plugins/crowds/runtime/Crowd.ts:35](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/crowds/runtime/Crowd.ts#L35)

Whether the crowd is running (its assets loaded).

##### Returns

`boolean`

***

### stats

#### Get Signature

```ts
get stats(): Readonly<CrowdStats> | null;
```

Defined in: [src/plugins/crowds/runtime/Crowd.ts:45](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/crowds/runtime/Crowd.ts#L45)

Agents by tier, simulation time and the hero pool's counters, updated each frame; null until running.

##### Returns

`Readonly`\<[`CrowdStats`](API-Interface-CrowdStats)\> \| `null`

***

### time

#### Get Signature

```ts
get time(): Readonly<TimeState>;
```

Defined in: [src/engine/core/Component.ts:99](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L99)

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

Defined in: [src/engine/core/Component.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L57)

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

Defined in: [src/engine/core/Component.ts:88](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L88)

A handle on this component's World (ADR 0132): the same one `Engine.findWorld` returns. Load
a scene into it, pause, connect or destroy it: `this.world.loadScene("scenes/level2.scene.json")`.
Throws for a World no Engine owns.

##### Returns

[`WorldHandle`](API-Interface-WorldHandle)

#### Inherited from

[`Component`](API-Class-Component).[`world`](API-Class-Component#world)

## Methods

### agentPosition()

```ts
agentPosition(id, out): boolean;
```

Defined in: [src/plugins/crowds/runtime/Crowd.ts:70](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/crowds/runtime/Crowd.ts#L70)

Agent `id`'s position into `out`; false once it has despawned.

#### Parameters

##### id

`number`

##### out

[`CrowdVector`](API-Interface-CrowdVector)

#### Returns

`boolean`

***

### demote()

```ts
demote(id): boolean;
```

Defined in: [src/plugins/crowds/runtime/Crowd.ts:65](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/crowds/runtime/Crowd.ts#L65)

Puts a promoted agent back into the crowd.

#### Parameters

##### id

`number`

#### Returns

`boolean`

***

### instantiate()

```ts
instantiate(prefabPath, options?): GameObject;
```

Defined in: [src/engine/core/Component.ts:109](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L109)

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

***

### overlap()

```ts
overlap(
   center, 
   radius, 
   out
): number;
```

Defined in: [src/plugins/crowds/runtime/Crowd.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/crowds/runtime/Crowd.ts#L50)

The ids of agents whose capsule is within `radius` of `center`, into `out` (at most `out.length`); returns how many.

#### Parameters

##### center

[`CrowdVector`](API-Interface-CrowdVector)

##### radius

`number`

##### out

`number`[]

#### Returns

`number`

***

### promote()

```ts
promote(id): boolean;
```

Defined in: [src/plugins/crowds/runtime/Crowd.ts:60](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/crowds/runtime/Crowd.ts#L60)

Promotes agent `id` into a hero until `demote` (gameplay touched it); false with no free hero.

#### Parameters

##### id

`number`

#### Returns

`boolean`

***

### raycast()

```ts
raycast(
   origin, 
   direction, 
   maxDistance, 
   out?
): CrowdRaycastHit | null;
```

Defined in: [src/plugins/crowds/runtime/Crowd.ts:55](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/crowds/runtime/Crowd.ts#L55)

The nearest agent along a ray within `maxDistance`, into `out` (or a record the crowd reuses); null when none.

#### Parameters

##### origin

[`CrowdVector`](API-Interface-CrowdVector)

##### direction

[`CrowdVector`](API-Interface-CrowdVector)

##### maxDistance

`number`

##### out?

[`CrowdRaycastHit`](API-Interface-CrowdRaycastHit)

#### Returns

[`CrowdRaycastHit`](API-Interface-CrowdRaycastHit) \| `null`

***

### react()

```ts
react(
   position, 
   radius, 
   kind
): number;
```

Defined in: [src/plugins/crowds/runtime/Crowd.ts:75](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/crowds/runtime/Crowd.ts#L75)

Agents within `radius` of `position` stop, or flee from it, for a few seconds; returns how many reacted.

#### Parameters

##### position

[`CrowdVector`](API-Interface-CrowdVector)

##### radius

`number`

##### kind

[`CrowdReaction`](API-Type-CrowdReaction)

#### Returns

`number`
