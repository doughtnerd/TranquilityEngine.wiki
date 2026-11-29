# Class: NavGroup

Defined in: [src/plugins/navigation/runtime/components.ts:277](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L277)

A group: members move together in a formation or a flock towards the group's destination.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new NavGroup(): NavGroup;
```

#### Returns

`NavGroup`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### acceptJoiners

```ts
acceptJoiners: boolean = true;
```

Defined in: [src/plugins/navigation/runtime/components.ts:304](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L304)

***

### agentType

```ts
agentType: string = "";
```

Defined in: [src/plugins/navigation/runtime/components.ts:279](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L279)

The agent type the group body plans with; "" = the first type.

***

### bendColumns

```ts
bendColumns: boolean = true;
```

Defined in: [src/plugins/navigation/runtime/components.ts:301](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L301)

***

### catchUp

```ts
catchUp: number = 2;
```

Defined in: [src/plugins/navigation/runtime/components.ts:289](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L289)

***

### flockAlignment

```ts
flockAlignment: number = 1;
```

Defined in: [src/plugins/navigation/runtime/components.ts:296](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L296)

***

### flockCohesion

```ts
flockCohesion: number = 0.5;
```

Defined in: [src/plugins/navigation/runtime/components.ts:297](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L297)

***

### flockRadius

```ts
flockRadius: number = 0;
```

Defined in: [src/plugins/navigation/runtime/components.ts:294](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L294)

***

### flockSeparation

```ts
flockSeparation: number = 1.5;
```

Defined in: [src/plugins/navigation/runtime/components.ts:295](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L295)

***

### formation

```ts
formation: string = "box";
```

Defined in: [src/plugins/navigation/runtime/components.ts:281](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L281)

***

### formationAsset

```ts
formationAsset: string = "";
```

Defined in: [src/plugins/navigation/runtime/components.ts:286](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L286)

A formation asset (`*.formation.json`, Foxfire's NavFormation): when set, its shape, layers, layer spacing and
painted mask replace `formation`, `layers` and `layerSpacing`.

***

### joinDistance

```ts
joinDistance: number = 4;
```

Defined in: [src/plugins/navigation/runtime/components.ts:305](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L305)

***

### layers

```ts
layers: number = 1;
```

Defined in: [src/plugins/navigation/runtime/components.ts:292](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L292)

***

### layerSpacing

```ts
layerSpacing: number = 0;
```

Defined in: [src/plugins/navigation/runtime/components.ts:293](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L293)

***

### maxMembers

```ts
maxMembers: number = 100;
```

Defined in: [src/plugins/navigation/runtime/components.ts:307](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L307)

***

### memberPriority

```ts
memberPriority: number = 20;
```

Defined in: [src/plugins/navigation/runtime/components.ts:290](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L290)

***

### merge

```ts
merge: boolean = true;
```

Defined in: [src/plugins/navigation/runtime/components.ts:308](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L308)

***

### mergePriority

```ts
mergePriority: number = 50;
```

Defined in: [src/plugins/navigation/runtime/components.ts:309](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L309)

***

### minPace

```ts
minPace: number = 0.25;
```

Defined in: [src/plugins/navigation/runtime/components.ts:291](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L291)

***

### mode

```ts
mode: string = "formation";
```

Defined in: [src/plugins/navigation/runtime/components.ts:280](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L280)

***

### passThroughEachOther

```ts
passThroughEachOther: boolean = false;
```

Defined in: [src/plugins/navigation/runtime/components.ts:303](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L303)

***

### sameGoalDistance

```ts
sameGoalDistance: number = 5;
```

Defined in: [src/plugins/navigation/runtime/components.ts:306](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L306)

***

### slack

```ts
slack: number = 4;
```

Defined in: [src/plugins/navigation/runtime/components.ts:288](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L288)

***

### spacing

```ts
spacing: number = 3;
```

Defined in: [src/plugins/navigation/runtime/components.ts:287](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L287)

***

### squeeze

```ts
squeeze: boolean = true;
```

Defined in: [src/plugins/navigation/runtime/components.ts:299](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L299)

***

### surround

```ts
surround: boolean = true;
```

Defined in: [src/plugins/navigation/runtime/components.ts:298](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L298)

***

### swapSlots

```ts
swapSlots: boolean = true;
```

Defined in: [src/plugins/navigation/runtime/components.ts:300](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L300)

***

### turnInPlace

```ts
turnInPlace: boolean = true;
```

Defined in: [src/plugins/navigation/runtime/components.ts:302](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L302)

## Accessors

### enabled

#### Get Signature

```ts
get enabled(): boolean;
```

Defined in: [src/engine/core/Component.ts:62](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L62)

##### Returns

`boolean`

#### Set Signature

```ts
set enabled(value): void;
```

Defined in: [src/engine/core/Component.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L66)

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

Defined in: [src/engine/core/Component.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L42)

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

Defined in: [src/engine/core/Component.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L73)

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

Defined in: [src/engine/core/Component.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L37)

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

Defined in: [src/engine/core/Component.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L50)

The node this component acts for: the node itself when attached directly, or the parent
node when this component lives on a component node (ADR 0009).

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`Component`](API-Class-Component).[`owner`](API-Class-Component#owner)

***

### pathState

#### Get Signature

```ts
get pathState(): NavPathState;
```

Defined in: [src/plugins/navigation/runtime/components.ts:337](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L337)

##### Returns

[`NavPathState`](API-Type-NavPathState)

***

### remainingDistance

#### Get Signature

```ts
get remainingDistance(): number;
```

Defined in: [src/plugins/navigation/runtime/components.ts:341](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L341)

##### Returns

`number`

***

### time

#### Get Signature

```ts
get time(): Readonly<TimeState>;
```

Defined in: [src/engine/core/Component.ts:98](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L98)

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

Defined in: [src/engine/core/Component.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L56)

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

Defined in: [src/engine/core/Component.ts:87](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L87)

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

Defined in: [src/engine/core/Component.ts:108](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L108)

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

### join()

```ts
join(agent): void;
```

Defined in: [src/plugins/navigation/runtime/components.ts:316](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L316)

Adds an agent to the group.

#### Parameters

##### agent

[`NavAgent`](API-Class-NavAgent)

#### Returns

`void`

***

### leave()

```ts
leave(agent, goal?): void;
```

Defined in: [src/plugins/navigation/runtime/components.ts:322](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L322)

Takes an agent out of the group, optionally sending it to `goal`.

#### Parameters

##### agent

[`NavAgent`](API-Class-NavAgent)

##### goal?

[`Vec3Input`](API-Type-Vec3Input)

#### Returns

`void`

***

### setDestination()

```ts
setDestination(point): void;
```

Defined in: [src/plugins/navigation/runtime/components.ts:328](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L328)

Sends the group to `point`.

#### Parameters

##### point

[`Vec3Input`](API-Type-Vec3Input)

#### Returns

`void`

***

### setMask()

```ts
setMask(
   bits, 
   width?, 
   height?
): void;
```

Defined in: [src/plugins/navigation/runtime/components.ts:333](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L333)

A painted formation (`formation: "mask"`): `width` × `height` cells, row 0 the front; null drops it.

#### Parameters

##### bits

readonly `boolean`[] \| `null`

##### width?

`number` = `0`

##### height?

`number` = `0`

#### Returns

`void`
