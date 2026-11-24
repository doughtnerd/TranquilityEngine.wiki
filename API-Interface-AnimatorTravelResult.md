# Interface: AnimatorTravelResult

Defined in: [src/plugins/animation/runtime/types.ts:138](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L138)

What the promise of `Animator.travel` resolves with: it never rejects, and never hangs.

## Properties

### reason

```ts
readonly reason: "interrupted" | "arrived" | "unreachable";
```

Defined in: [src/plugins/animation/runtime/types.ts:144](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L144)

`arrived`: the machine entered the state (at once when it was already there); `unreachable`: no path leads there
(or the graph has no such state or layer), with a warning; `interrupted`: another `travel` or `jump` on the machine,
or the Animator losing its instance, came first.
