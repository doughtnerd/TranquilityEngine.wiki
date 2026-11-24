# Interface: Tween

Defined in: [src/plugins/animation/runtime/types.ts:280](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L280)

A running tween, sequence or parallel group (ADR 0371, 0372). Awaitable: it resolves with a reason when it ends. A
tween starts at the next animation update after `tween()` returns; until then, passing it to `sequence()` or
`parallel()` hands its timing to the group. A tween that has started can't join a group.

## Extends

- `PromiseLike`\<[`TweenResult`](API-Interface-TweenResult)\>

## Properties

### isPlaying

```ts
readonly isPlaying: boolean;
```

Defined in: [src/plugins/animation/runtime/types.ts:282](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L282)

True until it ends.

## Methods

### pause()

```ts
pause(): void;
```

Defined in: [src/plugins/animation/runtime/types.ts:284](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L284)

Hold it where it is.

#### Returns

`void`

***

### resume()

```ts
resume(): void;
```

Defined in: [src/plugins/animation/runtime/types.ts:286](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L286)

Continue after `pause()`.

#### Returns

`void`

***

### stop()

```ts
stop(): void;
```

Defined in: [src/plugins/animation/runtime/types.ts:288](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L288)

End it now, leaving the field where it is; resolves with `stopped`.

#### Returns

`void`

***

### then()

```ts
then<TResult1, TResult2>(onfulfilled?, onrejected?): PromiseLike<TResult1 | TResult2>;
```

Defined in: [node\_modules/typescript/lib/lib.es5.d.ts:1544](https://github.com/doughtnerd/TranquilityEngine/blob/master/node_modules/typescript/lib/lib.es5.d.ts#L1544)

Attaches callbacks for the resolution and/or rejection of the Promise.

#### Type Parameters

##### TResult1

`TResult1` = [`TweenResult`](API-Interface-TweenResult)

##### TResult2

`TResult2` = `never`

#### Parameters

##### onfulfilled?

((`value`) => `TResult1` \| `PromiseLike`\<`TResult1`\>) \| `null`

The callback to execute when the Promise is resolved.

##### onrejected?

((`reason`) => `TResult2` \| `PromiseLike`\<`TResult2`\>) \| `null`

The callback to execute when the Promise is rejected.

#### Returns

`PromiseLike`\<`TResult1` \| `TResult2`\>

A Promise for the completion of which ever callback is executed.

#### Inherited from

`PromiseLike.then`
