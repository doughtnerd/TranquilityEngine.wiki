# Class: NavAgent

Defined in: [src/plugins/navigation/runtime/components.ts:184](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L184)

A navigation agent: walks, flies or both by its agent type, avoiding other agents. With `updatePosition` /
`updateRotation` off, the node is left alone (drive it yourself from `desiredVelocity`).

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new NavAgent(): NavAgent;
```

#### Returns

`NavAgent`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### agentType

```ts
agentType: string = "";
```

Defined in: [src/plugins/navigation/runtime/components.ts:186](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L186)

The agent type's id (project settings); "" = the first type.

***

### areaCosts

```ts
areaCosts: Record<string, number | "excluded"> = {};
```

Defined in: [src/plugins/navigation/runtime/components.ts:196](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L196)

Per-area costs over the type's: `{ areaId: cost | "excluded" }`.

***

### chaseGoal

```ts
chaseGoal: boolean = false;
```

Defined in: [src/plugins/navigation/runtime/components.ts:200](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L200)

Chase `initialGoal` (follow it as it moves) instead of going to where it is once.

***

### chaseRepathDistance

```ts
chaseRepathDistance: number = 1;
```

Defined in: [src/plugins/navigation/runtime/components.ts:202](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L202)

While chasing `initialGoal`: plan a new path once it has moved this far (metres).

***

### initialGoal

```ts
initialGoal: GameObject | null = null;
```

Defined in: [src/plugins/navigation/runtime/components.ts:198](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L198)

Where the agent heads as soon as it starts (Foxfire's NavAgentAuthoring `InitialGoal`); null = nowhere.

***

### priority

```ts
priority: number = -1;
```

Defined in: [src/plugins/navigation/runtime/components.ts:194](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L194)

Avoidance priority; −1 = the type's. (Avoidance layers are the type's, as in Foxfire.)

***

### speed

```ts
speed: number = 0;
```

Defined in: [src/plugins/navigation/runtime/components.ts:188](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L188)

0 = the type's.

***

### turnSpeed

```ts
turnSpeed: number = 0;
```

Defined in: [src/plugins/navigation/runtime/components.ts:190](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L190)

0 = the type's.

***

### updatePosition

```ts
updatePosition: boolean = true;
```

Defined in: [src/plugins/navigation/runtime/components.ts:191](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L191)

***

### updateRotation

```ts
updateRotation: boolean = true;
```

Defined in: [src/plugins/navigation/runtime/components.ts:192](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L192)

## Accessors

### desiredVelocity

#### Get Signature

```ts
get desiredVelocity(): Vector3;
```

Defined in: [src/plugins/navigation/runtime/components.ts:249](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L249)

The velocity the agent wants (before avoidance limits; what to drive a node with). A copy.

##### Returns

[`Vector3`](API-Class-Vector3)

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

### isWaitingForChunk

#### Get Signature

```ts
get isWaitingForChunk(): boolean;
```

Defined in: [src/plugins/navigation/runtime/components.ts:260](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L260)

True while the agent waits for its chunk to load.

##### Returns

`boolean`

***

### mode

#### Get Signature

```ts
get mode(): NavMode;
```

Defined in: [src/plugins/navigation/runtime/components.ts:238](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L238)

##### Returns

[`NavMode`](API-Type-NavMode)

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

### path

#### Get Signature

```ts
get path(): NavWaypoint[];
```

Defined in: [src/plugins/navigation/runtime/components.ts:265](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L265)

The current path's waypoints (empty without one).

##### Returns

[`NavWaypoint`](API-Interface-NavWaypoint)[]

***

### pathState

#### Get Signature

```ts
get pathState(): NavPathState;
```

Defined in: [src/plugins/navigation/runtime/components.ts:234](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L234)

##### Returns

[`NavPathState`](API-Type-NavPathState)

***

### remainingDistance

#### Get Signature

```ts
get remainingDistance(): number;
```

Defined in: [src/plugins/navigation/runtime/components.ts:255](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L255)

Distance left along the path.

##### Returns

`number`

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

### velocity

#### Get Signature

```ts
get velocity(): Vector3;
```

Defined in: [src/plugins/navigation/runtime/components.ts:243](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L243)

Velocity in the last step (units/s). A copy.

##### Returns

[`Vector3`](API-Class-Vector3)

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

### chase()

```ts
chase(node, repathDistance?): void;
```

Defined in: [src/plugins/navigation/runtime/components.ts:219](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L219)

Follows `node` (another agent, a NavSurround / NavFlowGoal target, or any node), planning a new path whenever
it has moved `repathDistance` metres (default 1) from where the current path ends.

#### Parameters

##### node

[`GameObject`](API-Class-GameObject)

##### repathDistance?

`number` = `1`

#### Returns

`void`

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

### setDestination()

```ts
setDestination(point): void;
```

Defined in: [src/plugins/navigation/runtime/components.ts:211](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L211)

Plans a path to `point` and follows it.

#### Parameters

##### point

[`Vec3Input`](API-Type-Vec3Input)

#### Returns

`void`

***

### stop()

```ts
stop(): void;
```

Defined in: [src/plugins/navigation/runtime/components.ts:225](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L225)

Drops the path or chase and stops.

#### Returns

`void`

***

### warp()

```ts
warp(point): void;
```

Defined in: [src/plugins/navigation/runtime/components.ts:230](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L230)

Moves the agent to `point` at once (snapped to the navmesh), dropping its path.

#### Parameters

##### point

[`Vec3Input`](API-Type-Vec3Input)

#### Returns

`void`
