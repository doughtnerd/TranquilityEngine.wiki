# Class: SubtitleDisplay

Defined in: [src/plugins/subtitles/runtime/SubtitleDisplay.ts:35](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/subtitles/runtime/SubtitleDisplay.ts#L35)

A user script. Subclass it, implement lifecycle methods, and attach it to nodes.

```ts
@behavior("game.Spinner")
export class Spinner extends GameBehavior {
  @field(Number) speed = 90;
  update() { this.transform.rotation2D += this.speed * Time.deltaTime; }
}
```

## Extends

- [`GameBehavior`](API-Class-GameBehavior)

## Constructors

### Constructor

```ts
new SubtitleDisplay(): SubtitleDisplay;
```

#### Returns

`SubtitleDisplay`

#### Inherited from

[`GameBehavior`](API-Class-GameBehavior).[`constructor`](API-Class-GameBehavior#constructor)

## Properties

### captions

```ts
captions: boolean = true;
```

Defined in: [src/plugins/subtitles/runtime/SubtitleDisplay.ts:58](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/subtitles/runtime/SubtitleDisplay.ts#L58)

Shows captions when the player's setting allows.

***

### document

```ts
document: string = "";
```

Defined in: [src/plugins/subtitles/runtime/SubtitleDisplay.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/subtitles/runtime/SubtitleDisplay.ts#L37)

A `*.ui.xml` replacing the built-in one: it needs `#subtitles` with a `<Template>` holding `.speaker` and `.line` texts.

***

### fadeIn

```ts
fadeIn: number = 0.12;
```

Defined in: [src/plugins/subtitles/runtime/SubtitleDisplay.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/subtitles/runtime/SubtitleDisplay.ts#L54)

Seconds.

***

### fadeOut

```ts
fadeOut: number = 0.2;
```

Defined in: [src/plugins/subtitles/runtime/SubtitleDisplay.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/subtitles/runtime/SubtitleDisplay.ts#L56)

Seconds.

***

### margin

```ts
margin: number = 8;
```

Defined in: [src/plugins/subtitles/runtime/SubtitleDisplay.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/subtitles/runtime/SubtitleDisplay.ts#L42)

% of the canvas height from the edge (title-safe).

***

### maxLines

```ts
maxLines: number = 2;
```

Defined in: [src/plugins/subtitles/runtime/SubtitleDisplay.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/subtitles/runtime/SubtitleDisplay.ts#L46)

Lines per page before paging.

***

### maxStack

```ts
maxStack: number = 3;
```

Defined in: [src/plugins/subtitles/runtime/SubtitleDisplay.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/subtitles/runtime/SubtitleDisplay.ts#L48)

Rows on screen at once.

***

### maxWidth

```ts
maxWidth: number = 70;
```

Defined in: [src/plugins/subtitles/runtime/SubtitleDisplay.ts:44](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/subtitles/runtime/SubtitleDisplay.ts#L44)

% of the canvas width.

***

### position

```ts
position: "top" | "bottom" = "bottom";
```

Defined in: [src/plugins/subtitles/runtime/SubtitleDisplay.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/subtitles/runtime/SubtitleDisplay.ts#L40)

***

### sizeScale

```ts
sizeScale: number = 1;
```

Defined in: [src/plugins/subtitles/runtime/SubtitleDisplay.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/subtitles/runtime/SubtitleDisplay.ts#L50)

Multiplies the size presets.

***

### speakerNames

```ts
speakerNames: SpeakerNameMode = "always";
```

Defined in: [src/plugins/subtitles/runtime/SubtitleDisplay.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/subtitles/runtime/SubtitleDisplay.ts#L52)

`always`, `whenSeveral` (only while two or more speakers are shown) or `never`.

***

### stylesheet

```ts
stylesheet: string = "";
```

Defined in: [src/plugins/subtitles/runtime/SubtitleDisplay.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/subtitles/runtime/SubtitleDisplay.ts#L39)

A `*.ui.css` applied after the built-in one (themes override its variables).

***

### executionOrder

```ts
static executionOrder: number = 0;
```

Defined in: [src/engine/core/Component.ts:258](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L258)

Lower values run earlier within the same hook.

#### Inherited from

[`GameBehavior`](API-Class-GameBehavior).[`executionOrder`](API-Class-GameBehavior#executionorder)

## Accessors

### abortSignal

#### Get Signature

```ts
get abortSignal(): AbortSignal;
```

Defined in: [src/engine/core/Component.ts:279](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L279)

Aborted when this behavior is disabled or destroyed. Use it for fetch and other non-engine async work.

##### Returns

`AbortSignal`

#### Inherited from

[`GameBehavior`](API-Class-GameBehavior).[`abortSignal`](API-Class-GameBehavior#abortsignal)

***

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

[`GameBehavior`](API-Class-GameBehavior).[`enabled`](API-Class-GameBehavior#enabled)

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

[`GameBehavior`](API-Class-GameBehavior).[`gameObject`](API-Class-GameBehavior#gameobject)

***

### input

#### Get Signature

```ts
get input(): PlayerInput;
```

Defined in: [src/engine/core/Component.ts:273](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L273)

The input of the player controlling this behavior's node (ADR 0336, 0337): the pawn's actions
(the nearest node up with `ControlledBy` or an action set), else player 0's.
`this.input.vector2("move")`, `this.input.performed("jump")`, `this.input.on("heavy", "performed", fn)`.

##### Returns

[`PlayerInput`](API-Class-PlayerInput)

#### Inherited from

[`GameBehavior`](API-Class-GameBehavior).[`input`](API-Class-GameBehavior#input)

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

[`GameBehavior`](API-Class-GameBehavior).[`isActiveAndEnabled`](API-Class-GameBehavior#isactiveandenabled)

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

[`GameBehavior`](API-Class-GameBehavior).[`node`](API-Class-GameBehavior#node)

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

[`GameBehavior`](API-Class-GameBehavior).[`owner`](API-Class-GameBehavior#owner)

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

[`GameBehavior`](API-Class-GameBehavior).[`time`](API-Class-GameBehavior#time)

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

[`GameBehavior`](API-Class-GameBehavior).[`transform`](API-Class-GameBehavior#transform)

***

### wait

#### Get Signature

```ts
get wait(): Waits;
```

Defined in: [src/engine/core/Component.ts:264](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L264)

Engine-scheduled waits that respect pause and time scale, cancelled on disable/destroy (ADR 0018).

##### Returns

[`Waits`](API-Class-Waits)

#### Inherited from

[`GameBehavior`](API-Class-GameBehavior).[`wait`](API-Class-GameBehavior#wait)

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

[`GameBehavior`](API-Class-GameBehavior).[`world`](API-Class-GameBehavior#world)

## Methods

### awake()?

```ts
awake?(): void | Promise<void>;
```

Defined in: [src/engine/core/Component.ts:151](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L151)

#### Returns

`void` \| `Promise`\<`void`\>

#### Inherited from

[`GameBehavior`](API-Class-GameBehavior).[`awake`](API-Class-GameBehavior#awake)

***

### fixedUpdate()?

```ts
fixedUpdate?(): void;
```

Defined in: [src/engine/core/Component.ts:154](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L154)

#### Returns

`void`

#### Inherited from

[`GameBehavior`](API-Class-GameBehavior).[`fixedUpdate`](API-Class-GameBehavior#fixedupdate)

***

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

[`GameBehavior`](API-Class-GameBehavior).[`instantiate`](API-Class-GameBehavior#instantiate)

***

### lateUpdate()?

```ts
lateUpdate?(): void;
```

Defined in: [src/engine/core/Component.ts:156](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L156)

#### Returns

`void`

#### Inherited from

[`GameBehavior`](API-Class-GameBehavior).[`lateUpdate`](API-Class-GameBehavior#lateupdate)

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

#### Inherited from

[`GameBehavior`](API-Class-GameBehavior).[`onAudioMarker`](API-Class-GameBehavior#onaudiomarker)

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

#### Inherited from

[`GameBehavior`](API-Class-GameBehavior).[`onCollisionEnter`](API-Class-GameBehavior#oncollisionenter)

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

#### Inherited from

[`GameBehavior`](API-Class-GameBehavior).[`onCollisionExit`](API-Class-GameBehavior#oncollisionexit)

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

#### Inherited from

[`GameBehavior`](API-Class-GameBehavior).[`onCollisionStay`](API-Class-GameBehavior#oncollisionstay)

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

#### Inherited from

[`GameBehavior`](API-Class-GameBehavior).[`onControllerColliderHit`](API-Class-GameBehavior#oncontrollercolliderhit)

***

### onDestroy()

```ts
onDestroy(): void;
```

Defined in: [src/plugins/subtitles/runtime/SubtitleDisplay.ts:103](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/subtitles/runtime/SubtitleDisplay.ts#L103)

#### Returns

`void`

#### Overrides

[`GameBehavior`](API-Class-GameBehavior).[`onDestroy`](API-Class-GameBehavior#ondestroy)

***

### onDisable()

```ts
onDisable(): void;
```

Defined in: [src/plugins/subtitles/runtime/SubtitleDisplay.ts:97](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/subtitles/runtime/SubtitleDisplay.ts#L97)

#### Returns

`void`

#### Overrides

[`GameBehavior`](API-Class-GameBehavior).[`onDisable`](API-Class-GameBehavior#ondisable)

***

### onEnable()

```ts
onEnable(): void;
```

Defined in: [src/plugins/subtitles/runtime/SubtitleDisplay.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/subtitles/runtime/SubtitleDisplay.ts#L73)

#### Returns

`void`

#### Overrides

[`GameBehavior`](API-Class-GameBehavior).[`onEnable`](API-Class-GameBehavior#onenable)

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

#### Inherited from

[`GameBehavior`](API-Class-GameBehavior).[`onJointBreak`](API-Class-GameBehavior#onjointbreak)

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

#### Inherited from

[`GameBehavior`](API-Class-GameBehavior).[`onMusicBar`](API-Class-GameBehavior#onmusicbar)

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

#### Inherited from

[`GameBehavior`](API-Class-GameBehavior).[`onMusicBeat`](API-Class-GameBehavior#onmusicbeat)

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

#### Inherited from

[`GameBehavior`](API-Class-GameBehavior).[`onMusicCue`](API-Class-GameBehavior#onmusiccue)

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

#### Inherited from

[`GameBehavior`](API-Class-GameBehavior).[`onTriggerEnter`](API-Class-GameBehavior#ontriggerenter)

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

#### Inherited from

[`GameBehavior`](API-Class-GameBehavior).[`onTriggerExit`](API-Class-GameBehavior#ontriggerexit)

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

#### Inherited from

[`GameBehavior`](API-Class-GameBehavior).[`onTriggerStay`](API-Class-GameBehavior#ontriggerstay)

***

### start()?

```ts
start?(): void | Promise<void>;
```

Defined in: [src/engine/core/Component.ts:153](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L153)

#### Returns

`void` \| `Promise`\<`void`\>

#### Inherited from

[`GameBehavior`](API-Class-GameBehavior).[`start`](API-Class-GameBehavior#start)

***

### update()

```ts
update(): void;
```

Defined in: [src/plugins/subtitles/runtime/SubtitleDisplay.ts:109](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/subtitles/runtime/SubtitleDisplay.ts#L109)

#### Returns

`void`

#### Overrides

[`GameBehavior`](API-Class-GameBehavior).[`update`](API-Class-GameBehavior#update)
