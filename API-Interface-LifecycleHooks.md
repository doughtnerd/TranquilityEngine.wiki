# Interface: LifecycleHooks

Defined in: [src/engine/core/Component.ts:150](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L150)

Lifecycle hooks a GameBehavior may implement (ADR 0007). All are optional.

## Extended by

- [`GameBehavior`](API-Class-GameBehavior)

## Methods

### awake()?

```ts
awake?(): void | Promise<void>;
```

Defined in: [src/engine/core/Component.ts:151](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L151)

#### Returns

`void` \| `Promise`\<`void`\>

***

### fixedUpdate()?

```ts
fixedUpdate?(): void;
```

Defined in: [src/engine/core/Component.ts:154](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L154)

#### Returns

`void`

***

### lateUpdate()?

```ts
lateUpdate?(): void;
```

Defined in: [src/engine/core/Component.ts:156](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L156)

#### Returns

`void`

***

### onAudioMarker()?

```ts
onAudioMarker?(e): void;
```

Defined in: [src/engine/core/Component.ts:197](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L197)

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

Defined in: [src/engine/core/Component.ts:168](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L168)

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

Defined in: [src/engine/core/Component.ts:171](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L171)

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

Defined in: [src/engine/core/Component.ts:170](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L170)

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

Defined in: [src/engine/core/Component.ts:175](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L175)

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

Defined in: [src/engine/core/Component.ts:158](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L158)

#### Returns

`void`

***

### onDisable()?

```ts
onDisable?(): void;
```

Defined in: [src/engine/core/Component.ts:157](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L157)

#### Returns

`void`

***

### onEnable()?

```ts
onEnable?(): void;
```

Defined in: [src/engine/core/Component.ts:152](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L152)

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

Defined in: [src/engine/core/Component.ts:173](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L173)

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

Defined in: [src/engine/core/Component.ts:184](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L184)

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

Defined in: [src/engine/core/Component.ts:182](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L182)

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

Defined in: [src/engine/core/Component.ts:189](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L189)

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

Defined in: [src/engine/core/Component.ts:163](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L163)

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

Defined in: [src/engine/core/Component.ts:166](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L166)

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

Defined in: [src/engine/core/Component.ts:165](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L165)

Every fixed step after onTriggerEnter while the two still overlap (ADR 0093).

#### Parameters

##### other

[`Component`](API-Class-Component)

#### Returns

`void`

***

### start()?

```ts
start?(): void | Promise<void>;
```

Defined in: [src/engine/core/Component.ts:153](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L153)

#### Returns

`void` \| `Promise`\<`void`\>

***

### update()?

```ts
update?(): void;
```

Defined in: [src/engine/core/Component.ts:155](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L155)

#### Returns

`void`
