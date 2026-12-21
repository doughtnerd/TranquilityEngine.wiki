# Abstract Class: Component

Defined in: [src/engine/core/Component.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L28)

Base class for everything attached to a node: built-in engine components and user
GameBehaviors (ADR 0007, 0009). Instances are created by the engine
(`node.addBehavior(Type)` or scene loading), never with `new` by game code.

## Extended by

- [`NavAgent`](API-Class-NavAgent)
- [`NavAvoidanceObstacle`](API-Class-NavAvoidanceObstacle)
- [`NavChunk`](API-Class-NavChunk)
- [`NavCostVolume`](API-Class-NavCostVolume)
- [`NavFlowGoal`](API-Class-NavFlowGoal)
- [`NavGate`](API-Class-NavGate)
- [`NavGroup`](API-Class-NavGroup)
- [`NavModifierVolume`](API-Class-NavModifierVolume)
- [`NavObstacle`](API-Class-NavObstacle)
- [`NavResolutionVolume`](API-Class-NavResolutionVolume)
- [`NavSurface`](API-Class-NavSurface)
- [`NavSurround`](API-Class-NavSurround)
- [`Replicated`](API-Class-Replicated)
- [`GameBehavior`](API-Class-GameBehavior)
- [`Streaming`](API-Class-Streaming)
- [`StreamingSource`](API-Class-StreamingSource)
- [`SceneInstance`](API-Class-SceneInstance)
- [`Camera`](API-Class-Camera)
- [`Fog`](API-Class-Fog)
- [`FogVolume`](API-Class-FogVolume)
- [`IndoorFog`](API-Class-IndoorFog)
- [`LODGroup`](API-Class-LODGroup)
- [`LensFlare`](API-Class-LensFlare)
- [`Light`](API-Class-Light)
- [`PlanarReflectionProbe`](API-Class-PlanarReflectionProbe)
- [`ReflectionProbe`](API-Class-ReflectionProbe)
- [`WindZone`](API-Class-WindZone)
- [`InputContext`](API-Class-InputContext)
- [`Sky`](API-Class-Sky)
- [`SpriteRenderer`](API-Class-SpriteRenderer)
- [`MeshRenderer`](API-Class-MeshRenderer)
- [`ParticleSystem`](API-Class-ParticleSystem)
- [`RigidBody2D`](API-Class-RigidBody2D)
- [`Collider2D`](API-Class-Collider2D)
- [`Joint2D`](API-Class-Joint2D)
- [`RigidBody`](API-Class-RigidBody)
- [`Collider`](API-Class-Collider)
- [`Joint`](API-Class-Joint)
- [`Buoyancy`](API-Class-Buoyancy)
- [`Tilemap`](API-Class-Tilemap)
- [`MapObject`](API-Class-MapObject)
- [`WaterSurface`](API-Class-WaterSurface)
- [`WaterWake`](API-Class-WaterWake)
- [`WaterDisturber`](API-Class-WaterDisturber)
- [`Decal2D`](API-Class-Decal2D)
- [`DecalProjector`](API-Class-DecalProjector)
- [`UIControlMapper`](API-Class-UIControlMapper)
- [`UIView`](API-Class-UIView)
- [`Environment`](API-Class-Environment)
- [`LightProbeVolume`](API-Class-LightProbeVolume)
- [`CompositeShadowCaster2D`](API-Class-CompositeShadowCaster2D)
- [`Light2D`](API-Class-Light2D)
- [`ShadowCaster2D`](API-Class-ShadowCaster2D)
- [`PostProcessing`](API-Class-PostProcessing)
- [`CameraShake`](API-Class-CameraShake)
- [`ShakeImpulseSource`](API-Class-ShakeImpulseSource)
- [`AudioSource`](API-Class-AudioSource)
- [`AudioListener`](API-Class-AudioListener)
- [`AudioOccluder`](API-Class-AudioOccluder)
- [`AudioReverbZone`](API-Class-AudioReverbZone)
- [`AudioZone`](API-Class-AudioZone)
- [`AudioPackageLoader`](API-Class-AudioPackageLoader)
- [`AudioSpeaker`](API-Class-AudioSpeaker)
- [`Animator`](API-Class-Animator)
- [`BoneAttachment`](API-Class-BoneAttachment)
- [`Skeleton`](API-Class-Skeleton)
- [`Skeleton2D`](API-Class-Skeleton2D)
- [`SkinnedMeshRenderer`](API-Class-SkinnedMeshRenderer)
- [`TimelineDirector`](API-Class-TimelineDirector)
- [`Ragdoll`](API-Class-Ragdoll)
- [`Crowd`](API-Class-Crowd)
- [`Terrain`](API-Class-Terrain)

## Constructors

### Constructor

```ts
new Component(): Component;
```

#### Returns

`Component`

## Accessors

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

## Methods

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
