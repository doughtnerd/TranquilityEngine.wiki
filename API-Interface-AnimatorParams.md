# Interface: AnimatorParams

Defined in: [src/plugins/animation/runtime/types.ts:218](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L218)

A typed view of one Animator's parameter row (`animatorParams(node)`, ADR 0372), for systems writing many Animators
(crowds). Look a name up once with `indexOf`, then set by index in the loop.

## Methods

### indexOf()

```ts
indexOf(name): number;
```

Defined in: [src/plugins/animation/runtime/types.ts:220](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L220)

The parameter's index in the row, or -1 when the graph has no such parameter.

#### Parameters

##### name

`string`

#### Returns

`number`

***

### set()

```ts
set(parameter, value): void;
```

Defined in: [src/plugins/animation/runtime/types.ts:222](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L222)

Write a parameter by name or index; checked against the parameter's declared kind.

#### Parameters

##### parameter

`string` \| `number`

##### value

[`AnimatorParameterValue`](API-Type-AnimatorParameterValue)

#### Returns

`void`
