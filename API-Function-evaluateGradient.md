# Function: evaluateGradient()

```ts
function evaluateGradient(
   g, 
   t, 
   out?
): number[] | Float32Array<ArrayBufferLike>;
```

Defined in: [src/engine/core/gradient.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/gradient.ts#L68)

The gradient's colour and alpha at `t` as 0–1 sRGB components and alpha, written into `out` (a new array when
none is given). Allocation-free with `out`, for code that evaluates it per vertex.

## Parameters

### g

[`Gradient`](API-Interface-Gradient)

### t

`number`

### out?

`number`[] \| `Float32Array`\<`ArrayBufferLike`\> = `...`

## Returns

`number`[] \| `Float32Array`\<`ArrayBufferLike`\>
