# Variable: Tweens

```ts
const Tweens: DataComponentDef<{
  count: ScalarType<"i32">;
  head: ScalarType<"i32">;
}, "tweens">;
```

Defined in: [src/plugins/animation/runtime/components/Tweens.ts:12](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/Tweens.ts#L12)

`count`: tweens running on the entity (group members included); `head`: the core handle (index and generation) of its
newest tween, or of the group program a newest member runs in.
