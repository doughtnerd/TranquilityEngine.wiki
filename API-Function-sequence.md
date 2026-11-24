# Function: sequence()

```ts
function sequence(...items): Tween;
```

Defined in: [src/plugins/animation/runtime/api.ts:21](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/api.ts#L21)

Play tweens (or groups) one after another, as one small timeline: `await sequence(t1, parallel(t2, t3))`. Pass tweens before they start.

## Parameters

### items

...[`Tween`](API-Interface-Tween)[]

## Returns

[`Tween`](API-Interface-Tween)
