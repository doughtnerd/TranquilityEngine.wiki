# Type Alias: TriggerEffect

```ts
type TriggerEffect = 
  | {
  mode: "off";
}
  | {
  mode: "resistance";
  start?: number;
  strength?: number;
}
  | {
  end?: number;
  mode: "weapon";
  start?: number;
  strength?: number;
}
  | {
  amplitude?: number;
  frequency?: number;
  mode: "vibration";
  start?: number;
};
```

Defined in: [src/engine/input/triggerEffects.ts:6](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/triggerEffects.ts#L6)

Adaptive trigger effects (DualSense): what a trigger feels like as it's pulled. Positions are
fractions of the trigger's travel (0 released, 1 fully pulled), strengths 0..1. Devices without
adaptive triggers ignore them.

## Union Members

### Type Literal

```ts
{
  mode: "off";
}
```

No effect: the trigger moves freely.

***

### Type Literal

```ts
{
  mode: "resistance";
  start?: number;
  strength?: number;
}
```

Constant resistance from `start` to the end of travel.

***

### Type Literal

```ts
{
  end?: number;
  mode: "weapon";
  start?: number;
  strength?: number;
}
```

A weapon's trigger: resistance from `start` that gives way with a click at `end`.

***

### Type Literal

```ts
{
  amplitude?: number;
  frequency?: number;
  mode: "vibration";
  start?: number;
}
```

Vibration from `start` to the end of travel, `frequency` in Hz (1..255).
