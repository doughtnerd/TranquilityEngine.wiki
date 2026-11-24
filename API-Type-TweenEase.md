# Type Alias: TweenEase

```ts
type TweenEase = 
  | "linear"
  | `${"in" | "out" | "inOut"}${"Sine" | "Quad" | "Cubic" | "Quart" | "Quint" | "Expo" | "Circ" | "Back" | "Elastic" | "Bounce"}`;
```

Defined in: [src/plugins/animation/runtime/types.ts:228](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L228)

Penner's easings by name (ADR 0371), as DOTween and PrimeTween name them.
