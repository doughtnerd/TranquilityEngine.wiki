# Interface: LifecycleHooks

Defined in: [src/engine/core/Component.ts:156](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L156)

Lifecycle hooks a GameBehavior may implement (ADR 0007). All are optional.

## Extended by

- [`GameBehavior`](API-Class-GameBehavior)

## Methods

### awake()?

```ts
awake?(): void | Promise<void>;
```

Defined in: [src/engine/core/Component.ts:157](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L157)

#### Returns

`void` \| `Promise`\<`void`\>

***

### fixedUpdate()?

```ts
fixedUpdate?(): void;
```

Defined in: [src/engine/core/Component.ts:160](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L160)

#### Returns

`void`

***

### lateUpdate()?

```ts
lateUpdate?(): void;
```

Defined in: [src/engine/core/Component.ts:162](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L162)

#### Returns

`void`

***

### onAudioMarker()?

```ts
onAudioMarker?(e): void;
```

Defined in: [src/engine/core/Component.ts:203](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L203)

A marker passing in the playlist an `AudioSource` on this node plays (ADR 0343): the Cue, Exit and Hit markers of its
samples and its sequences' `cue` and `exit` markers, every type (`e.type` says which), delivered by the audio system
(late update) on the first frame whose heard clock has passed it (`e.time` is exact). A playlist's beats and bars
reach `onMusicBeat`/`onMusicBar` from there too. Defining the hook is the subscription; the handle's
`onMarker(type, fn)` is the same for scripts that hold the handle.

#### Parameters

##### e

[`AudioMarkerEvent`](API-Interface-AudioMarkerEvent)

#### Returns

`void`

***

### onCollisionEnter()?

```ts
onCollisionEnter?(collision): void;
```

Defined in: [src/engine/core/Component.ts:174](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L174)

A Collision2D in 2D physics, a Collision in 3D physics: annotate the parameter with the one your game uses.

#### Parameters

##### collision

[`PhysicsCollision`](API-Interface-PhysicsCollision)

#### Returns

`void`

***

### onCollisionExit()?

```ts
onCollisionExit?(collision): void;
```

Defined in: [src/engine/core/Component.ts:177](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L177)

#### Parameters

##### collision

[`PhysicsCollision`](API-Interface-PhysicsCollision)

#### Returns

`void`

***

### onCollisionStay()?

```ts
onCollisionStay?(collision): void;
```

Defined in: [src/engine/core/Component.ts:176](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L176)

Every fixed step after onCollisionEnter while the two still touch (ADR 0093).

#### Parameters

##### collision

[`PhysicsCollision`](API-Interface-PhysicsCollision)

#### Returns

`void`

***

### onControllerColliderHit()?

```ts
onControllerColliderHit?(hit): void;
```

Defined in: [src/engine/core/Component.ts:181](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L181)

A CharacterController or CharacterController2D on this node ran into a collider during `move` (ADR 0091): a ControllerColliderHit or ControllerColliderHit2D.

#### Parameters

##### hit

[`PhysicsControllerHit`](API-Interface-PhysicsControllerHit)

#### Returns

`void`

***

### onDestroy()?

```ts
onDestroy?(): void;
```

Defined in: [src/engine/core/Component.ts:164](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L164)

#### Returns

`void`

***

### onDisable()?

```ts
onDisable?(): void;
```

Defined in: [src/engine/core/Component.ts:163](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L163)

#### Returns

`void`

***

### onEnable()?

```ts
onEnable?(): void;
```

Defined in: [src/engine/core/Component.ts:158](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L158)

#### Returns

`void`

***

### onJointBreak()?

```ts
onJointBreak?(
   joint, 
   force, 
   torque
): void;
```

Defined in: [src/engine/core/Component.ts:179](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L179)

A Joint or Joint2D on this node broke (its `breakForce` or `breakTorque` was exceeded); it is destroyed after this (ADR 0092).

#### Parameters

##### joint

[`Component`](API-Class-Component)

##### force

`number`

##### torque

`number`

#### Returns

`void`

***

### onMusicBar()?

```ts
onMusicBar?(e): void;
```

Defined in: [src/engine/core/Component.ts:190](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L190)

The first beat of each bar of that music (`e.beat` is 1), delivered as `onMusicBeat` is.

#### Parameters

##### e

[`MusicEvent`](API-Interface-MusicEvent)

#### Returns

`void`

***

### onMusicBeat()?

```ts
onMusicBeat?(e): void;
```

Defined in: [src/engine/core/Component.ts:188](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L188)

A beat of the playlist an `AudioSource` on this node plays, when its playing entry has a tempo (a Sequence with a
tempo, or a sample with one): delivered by the audio system (late update) on the first frame whose heard clock has
passed it. After a gap of more than one beat the beats coalesce into one call with `e.missed` set (ADR 0166, 0343).
Defining the hook is the subscription. `e` is reused: read it during the call, don't keep it.

#### Parameters

##### e

[`MusicEvent`](API-Interface-MusicEvent)

#### Returns

`void`

***

### onMusicCue()?

```ts
onMusicCue?(e): void;
```

Defined in: [src/engine/core/Component.ts:195](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L195)

A cue of ADR 0166's music events. Playlists report cues as markers (`onAudioMarker`), so it isn't called for them
(ADR 0343); kept so old scripts still compile.

#### Parameters

##### e

[`MusicEvent`](API-Interface-MusicEvent)

#### Returns

`void`

***

### onTriggerEnter()?

```ts
onTriggerEnter?(other): void;
```

Defined in: [src/engine/core/Component.ts:169](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L169)

The other collider: a Collider2D in 2D physics, a Collider in 3D physics (the physics plugins, ADR
0135). Annotate the parameter with the one your game uses: `onTriggerEnter(other: Collider2D)`.

#### Parameters

##### other

[`Component`](API-Class-Component)

#### Returns

`void`

***

### onTriggerExit()?

```ts
onTriggerExit?(other): void;
```

Defined in: [src/engine/core/Component.ts:172](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L172)

#### Parameters

##### other

[`Component`](API-Class-Component)

#### Returns

`void`

***

### onTriggerStay()?

```ts
onTriggerStay?(other): void;
```

Defined in: [src/engine/core/Component.ts:171](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L171)

Every fixed step after onTriggerEnter while the two still overlap (ADR 0093).

#### Parameters

##### other

[`Component`](API-Class-Component)

#### Returns

`void`

***

### onWaterImpact()?

```ts
onWaterImpact?(e): void;
```

Defined in: [src/engine/core/Component.ts:222](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L222)

A wave struck this node hard enough to throw spray (ADR 0663 §3): `e.kind` "hull" on a node with a `WaterWake`
(or a `WaterDisturber` with `impactSpray` above 0), "wall" on a `WaterSurface`'s node for its baked depth map's
walls near the camera. Delivered as `onWaterSplash` is, with the same caveats: client-only, near the camera,
visual feedback only, never for gameplay. `e` is reused.

#### Parameters

##### e

[`WaterImpactEvent`](API-Interface-WaterImpactEvent)

#### Returns

`void`

***

### onWaterSplash()?

```ts
onWaterSplash?(e): void;
```

Defined in: [src/engine/core/Component.ts:215](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L215)

This node fell into the water fast enough to splash (ADR 0663 §3): a body (a `Buoyancy`, a moving collider, a
`WaterDisturber`) whose footprint appeared on a `WaterSurface` while falling faster than 1.5 m/s. Delivered by the
Water plugin (late update) on the frame the splash burst plays, the same on every graphics tier (it stops only when
the surface's `interaction` is "off"). Defining the hook is the subscription. `e` is reused: read it during the
call, don't keep it.

Visual feedback, for a sound or an effect of your own: it fires only where water is drawn (never on a server), for
bodies the water near the camera reacts to, and isn't networked or deterministic. Never drive gameplay from it; use
`Buoyancy.submerged` or physics triggers for that.

#### Parameters

##### e

[`WaterSplashEvent`](API-Interface-WaterSplashEvent)

#### Returns

`void`

***

### onWorldPause()?

```ts
onWorldPause?(): void;
```

Defined in: [src/engine/core/Component.ts:227](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L227)

The World was paused (ADR 0615, `WorldHandle.pause()`): it stops stepping, and its sounds pause. Called once, at
the transition; a paused World's scripts don't run until `onWorldResume`.

#### Returns

`void`

***

### onWorldResume()?

```ts
onWorldResume?(): void;
```

Defined in: [src/engine/core/Component.ts:229](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L229)

The World was resumed after `onWorldPause` (ADR 0615). Content that waited held gets only `start`, at activation.

#### Returns

`void`

***

### start()?

```ts
start?(): void | Promise<void>;
```

Defined in: [src/engine/core/Component.ts:159](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L159)

#### Returns

`void` \| `Promise`\<`void`\>

***

### update()?

```ts
update?(): void;
```

Defined in: [src/engine/core/Component.ts:161](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L161)

#### Returns

`void`
