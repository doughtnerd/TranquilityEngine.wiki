# Class: Waits

Defined in: [src/engine/core/Component.ts:304](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L304)

Promise-based waits. Promises are resolved by the engine scheduler at a fixed point in the
frame, never by timers. If the owning behavior is disabled or destroyed first, the promise
is dropped and the awaiting function simply stops.

## Constructors

### Constructor

```ts
new Waits(owner): Waits;
```

Defined in: [src/engine/core/Component.ts:305](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L305)

#### Parameters

##### owner

[`GameBehavior`](API-Class-GameBehavior)

#### Returns

`Waits`

## Methods

### fixedStep()

```ts
fixedStep(): Promise<void>;
```

Defined in: [src/engine/core/Component.ts:325](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L325)

Resolve at the next fixed step, before `fixedUpdate`.

#### Returns

`Promise`\<`void`\>

***

### nextFrame()

```ts
nextFrame(): Promise<void>;
```

Defined in: [src/engine/core/Component.ts:320](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L320)

Resolve at the start of the next frame's update phase.

#### Returns

`Promise`\<`void`\>

***

### realtime()

```ts
realtime(seconds): Promise<void>;
```

Defined in: [src/engine/core/Component.ts:314](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L314)

Resolve after `seconds` of real time, ignoring pause and time scale.

#### Parameters

##### seconds

`number`

#### Returns

`Promise`\<`void`\>

***

### seconds()

```ts
seconds(seconds): Promise<void>;
```

Defined in: [src/engine/core/Component.ts:308](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L308)

Resolve after `seconds` of scaled game time.

#### Parameters

##### seconds

`number`

#### Returns

`Promise`\<`void`\>

***

### until()

```ts
until(predicate): Promise<void>;
```

Defined in: [src/engine/core/Component.ts:330](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L330)

Resolve on the first frame `predicate()` returns true.

#### Parameters

##### predicate

() => `boolean`

#### Returns

`Promise`\<`void`\>
