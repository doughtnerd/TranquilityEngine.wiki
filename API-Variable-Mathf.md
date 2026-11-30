# Variable: Mathf

```ts
const Mathf: object;
```

Defined in: [src/engine/core/mathf.ts:6](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/mathf.ts#L6)

## Type Declaration

### Deg2Rad

```ts
Deg2Rad: number = DEG2RAD;
```

Multiply degrees by this for radians (Unity's `Mathf.Deg2Rad`).

### PI

```ts
PI: number = Math.PI;
```

### Rad2Deg

```ts
Rad2Deg: number = RAD2DEG;
```

Multiply radians by this for degrees (Unity's `Mathf.Rad2Deg`).

### approximately()

```ts
approximately(
   a, 
   b, 
   epsilon?
): boolean;
```

#### Parameters

##### a

`number`

##### b

`number`

##### epsilon?

`number` = `1e-6`

#### Returns

`boolean`

### clamp()

```ts
clamp(
   value, 
   min, 
   max
): number;
```

#### Parameters

##### value

`number`

##### min

`number`

##### max

`number`

#### Returns

`number`

### inverseLerp()

```ts
inverseLerp(
   a, 
   b, 
   value
): number;
```

#### Parameters

##### a

`number`

##### b

`number`

##### value

`number`

#### Returns

`number`

### lerp()

```ts
lerp(
   a, 
   b, 
   t
): number;
```

#### Parameters

##### a

`number`

##### b

`number`

##### t

`number`

#### Returns

`number`

### randomRange()

```ts
randomRange(min, max): number;
```

#### Parameters

##### min

`number`

##### max

`number`

#### Returns

`number`

### repeat()

```ts
repeat(t, length): number;
```

#### Parameters

##### t

`number`

##### length

`number`

#### Returns

`number`
