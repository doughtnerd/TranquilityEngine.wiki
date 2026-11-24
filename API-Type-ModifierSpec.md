# Type Alias: ModifierSpec

```ts
type ModifierSpec = 
  | {
  deadzone: {
     max?: number;
     min?: number;
     shape?: "axial" | "radial";
  };
}
  | {
  negate:   | true
     | {
     x?: boolean;
     y?: boolean;
     z?: boolean;
   };
}
  | {
  swizzle: string;
}
  | {
  scale:   | number
     | {
     x?: number;
     y?: number;
     z?: number;
   };
}
  | {
  curve: {
     exponent: number;
  };
}
  | {
  smooth: {
     rate: number;
  };
};
```

Defined in: [src/engine/input/contextTypes.ts:8](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contextTypes.ts#L8)

Modifiers change a value, in order. On a mapping, or on the action (after every mapping's).

## Union Members

### Type Literal

```ts
{
  deadzone: {
     max?: number;
     min?: number;
     shape?: "axial" | "radial";
  };
}
```

Values under `min` read 0; the rest rescale to 0..1 up to `max` (default 1). `radial` (default for vectors) uses the length.

***

### Type Literal

```ts
{
  negate:   | true
     | {
     x?: boolean;
     y?: boolean;
     z?: boolean;
   };
}
```

Flip components: `{ negate: { y: true } }`; `true` flips all.

***

### Type Literal

```ts
{
  swizzle: string;
}
```

Reorder components: `"yx"` (a 1D control into Y), `"zyx"`…

***

### Type Literal

```ts
{
  scale:   | number
     | {
     x?: number;
     y?: number;
     z?: number;
   };
}
```

Multiply: one factor, or per component.

***

### Type Literal

```ts
{
  curve: {
     exponent: number;
  };
}
```

Response curve: each component's magnitude to the power `exponent`, sign kept.

***

### Type Literal

```ts
{
  smooth: {
     rate: number;
  };
}
```

Exponential smoothing toward the input, `rate` per second (higher follows faster).
