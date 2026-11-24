# Class: ParticleSystem

Defined in: [src/engine/render/components.ts:674](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L674)

Plays a particle effect asset at its node (ADR 0057, 0060): a `*.particles.json` graph authored
in the Particle Graph. Particles follow the World's time, so pausing time pauses them, and they
are cosmetic: never replicated, simulated on each client.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new ParticleSystem(): ParticleSystem;
```

#### Returns

`ParticleSystem`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### destroyOnFinish

```ts
destroyOnFinish: boolean = false;
```

Defined in: [src/engine/render/components.ts:693](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L693)

Destroy the node once a non-looping effect has finished and its last particle is gone.

***

### effect

```ts
effect: string = "";
```

Defined in: [src/engine/render/components.ts:676](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L676)

The particle effect asset (`asset:effects/sparks.particles.json`).

***

### ~~embeddedEffect~~

```ts
embeddedEffect: Record<string, unknown> | null = null;
```

Defined in: [src/engine/render/components.ts:681](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L681)

#### Deprecated

Effects are assets (ADR 0060); the editor moves embedded effects into asset files.
Still played, when `effect` is empty, so scenes saved before then keep working.

***

### emissionScale

```ts
emissionScale: number = 1;
```

Defined in: [src/engine/render/components.ts:691](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L691)

Multiplies emission rates, bursts and the particle limit.

***

### overrides

```ts
overrides: Record<string, ParticlePropertyValue> = {};
```

Defined in: [src/engine/render/components.ts:683](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L683)

This instance's values for the effect's exposed properties, by name (set them with `setProperty`).

***

### playOnAwake

```ts
playOnAwake: boolean = true;
```

Defined in: [src/engine/render/components.ts:685](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L685)

Start playing when the node is created. Off: wait for `play()`.

***

### seed

```ts
seed: number = 0;
```

Defined in: [src/engine/render/components.ts:698](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L698)

Random seed. 0 = a new random sequence every play; any other integer = the same particles every
play and restart, for replays, tests and lockstep.

***

### timeScale

```ts
timeScale: number = 1;
```

Defined in: [src/engine/render/components.ts:687](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L687)

Simulation speed (1 = normal), on top of the World's time scale.

***

### tint

```ts
tint: Color = Color.white;
```

Defined in: [src/engine/render/components.ts:689](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L689)

Multiplies the particles' start colours.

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

### isAlive

#### Get Signature

```ts
get isAlive(): boolean;
```

Defined in: [src/engine/render/components.ts:756](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L756)

True while emitting or any particle is still alive.

##### Returns

`boolean`

***

### isPlaying

#### Get Signature

```ts
get isPlaying(): boolean;
```

Defined in: [src/engine/render/components.ts:751](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L751)

True while emitting (not paused or stopped).

##### Returns

`boolean`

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

### particleCount

#### Get Signature

```ts
get particleCount(): number;
```

Defined in: [src/engine/render/components.ts:766](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L766)

Particles alive now, across every emitter.

##### Returns

`number`

***

### playTime

#### Get Signature

```ts
get playTime(): number;
```

Defined in: [src/engine/render/components.ts:761](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L761)

Seconds since the effect started (or restarted).

##### Returns

`number`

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

### clear()

```ts
clear(): void;
```

Defined in: [src/engine/render/components.ts:726](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L726)

Remove every particle, without stopping.

#### Returns

`void`

***

### emit()

```ts
emit(count): void;
```

Defined in: [src/engine/render/components.ts:731](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L731)

Emit `count` particles at once from every emitter (sub-emitters aside).

#### Parameters

##### count

`number`

#### Returns

`void`

***

### getProperty()

```ts
getProperty(name): 
  | ParticlePropertyValue
  | undefined;
```

Defined in: [src/engine/render/components.ts:741](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L741)

This instance's value of an exposed property, or undefined if it uses the effect's own value.

#### Parameters

##### name

`string`

#### Returns

  \| [`ParticlePropertyValue`](API-Type-ParticlePropertyValue)
  \| `undefined`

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

[`Component`](API-Class-Component).[`instantiate`](API-Class-Component#instantiate)

***

### pause()

```ts
pause(): void;
```

Defined in: [src/engine/render/components.ts:711](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L711)

Freeze the effect where it is; `play()` resumes it.

#### Returns

`void`

***

### play()

```ts
play(): void;
```

Defined in: [src/engine/render/components.ts:706](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L706)

Start, or resume after `pause()`.

#### Returns

`void`

***

### restart()

```ts
restart(): void;
```

Defined in: [src/engine/render/components.ts:721](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L721)

Start again from the beginning, removing the particles already out.

#### Returns

`void`

***

### sendEvent()

```ts
sendEvent(name): void;
```

Defined in: [src/engine/render/components.ts:746](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L746)

Send a custom event (an Event node named `name` in the graph), which starts or stops the systems it's wired to.

#### Parameters

##### name

`string`

#### Returns

`void`

***

### setProperty()

```ts
setProperty(name, value): void;
```

Defined in: [src/engine/render/components.ts:736](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L736)

Set one of the effect's exposed properties for this instance; it applies on the next frame.

#### Parameters

##### name

`string`

##### value

[`ParticlePropertyValue`](API-Type-ParticlePropertyValue)

#### Returns

`void`

***

### stop()

```ts
stop(options?): void;
```

Defined in: [src/engine/render/components.ts:716](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L716)

Stop emitting. Particles already out live out their lives, unless `clear` removes them at once.

#### Parameters

##### options?

###### clear?

`boolean`

#### Returns

`void`
