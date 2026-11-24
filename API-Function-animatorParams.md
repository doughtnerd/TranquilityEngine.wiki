# Function: animatorParams()

```ts
function animatorParams(node): AnimatorParams | null;
```

Defined in: [src/plugins/animation/runtime/api.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/api.ts#L34)

The parameter row of the Animator on `node`, for systems updating many Animators (crowds, ADR 0372); null when the node
has no Animator. Writes land in the next `animation.Gather`, as `Animator.set` does.

## Parameters

### node

[`GameObject`](API-Class-GameObject)

## Returns

[`AnimatorParams`](API-Interface-AnimatorParams) \| `null`
