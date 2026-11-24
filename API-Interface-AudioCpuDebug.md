# Interface: AudioCpuDebug

Defined in: [src/plugins/audio/runtime/debugTypes.ts:108](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L108)

`Audio.debug().cpu` (§1.3, architecture §4.3; Cp2 fills it).

## Properties

### clockStepMs

```ts
clockStepMs: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:114](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L114)

The smallest non-zero `Date.now` step seen in the worklet, ms; 0 = none yet.

***

### clockSteps

```ts
clockSteps: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:116](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L116)

Wall-clock steps clamped (count).

***

### hidden

```ts
hidden: string | null;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:122](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L122)

Why the figure is hidden (the clock is too coarse), else null.

***

### loadPermille

```ts
loadPermille: number | null;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:110](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L110)

Main's load figure, permille; null before the first window fills ("CPU not yet measured"), never 0 for unknown.

***

### refitResidual

```ts
refitResidual: number | null;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:118](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L118)

The live work-unit refit's residual; null until fitted.

***

### sections

```ts
sections: 
  | {
  buses: number;
  loudness: number;
  music: number;
  spatial: number;
  voices: number;
}
  | null;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:120](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L120)

Estimated share per section, permille; null until fitted.

***

### windowMs

```ts
windowMs: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:112](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L112)

The window the figure covers, ms.
