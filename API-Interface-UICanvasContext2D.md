# Interface: UICanvasContext2D

Defined in: [src/engine/ui/canvasContext.ts:20](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/canvasContext.ts#L20)

ADR 0667: the 2D context of a `<canvas>` UI element (`UICanvasElement.getContext("2d")`): a subset of Canvas2D's.

## Properties

### fillStyle

```ts
fillStyle: string;
```

Defined in: [src/engine/ui/canvasContext.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/canvasContext.ts#L22)

The fill colour, as CSS text (`#ffd966`, `rgba(…)`).

***

### font

```ts
font: string;
```

Defined in: [src/engine/ui/canvasContext.ts:30](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/canvasContext.ts#L30)

A CSS font (`bold 12px Inter`).

***

### globalAlpha

```ts
globalAlpha: number;
```

Defined in: [src/engine/ui/canvasContext.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/canvasContext.ts#L28)

0..1, multiplied into everything drawn.

***

### lineWidth

```ts
lineWidth: number;
```

Defined in: [src/engine/ui/canvasContext.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/canvasContext.ts#L26)

Stroke width in the drawing's pixels (before its transform).

***

### strokeStyle

```ts
strokeStyle: string;
```

Defined in: [src/engine/ui/canvasContext.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/canvasContext.ts#L24)

The stroke colour, as CSS text.

***

### textAlign

```ts
textAlign: UICanvasTextAlign;
```

Defined in: [src/engine/ui/canvasContext.ts:31](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/canvasContext.ts#L31)

***

### textBaseline

```ts
textBaseline: UICanvasTextBaseline;
```

Defined in: [src/engine/ui/canvasContext.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/canvasContext.ts#L32)

## Methods

### arc()

```ts
arc(
   x, 
   y, 
   radius, 
   startAngle, 
   endAngle, 
   counterclockwise?
): void;
```

Defined in: [src/engine/ui/canvasContext.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/canvasContext.ts#L52)

A circular arc about (x, y) from `startAngle` to `endAngle` (radians, clockwise unless `counterclockwise`).

#### Parameters

##### x

`number`

##### y

`number`

##### radius

`number`

##### startAngle

`number`

##### endAngle

`number`

##### counterclockwise?

`boolean`

#### Returns

`void`

***

### beginPath()

```ts
beginPath(): void;
```

Defined in: [src/engine/ui/canvasContext.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/canvasContext.ts#L48)

#### Returns

`void`

***

### clearRect()

```ts
clearRect(
   x, 
   y, 
   width, 
   height
): void;
```

Defined in: [src/engine/ui/canvasContext.ts:45](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/canvasContext.ts#L45)

Erase a rectangle to transparent.

#### Parameters

##### x

`number`

##### y

`number`

##### width

`number`

##### height

`number`

#### Returns

`void`

***

### closePath()

```ts
closePath(): void;
```

Defined in: [src/engine/ui/canvasContext.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/canvasContext.ts#L54)

#### Returns

`void`

***

### drawImage()

```ts
drawImage(
   image, 
   x, 
   y, 
   width?, 
   height?
): void;
```

Defined in: [src/engine/ui/canvasContext.ts:59](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/canvasContext.ts#L59)

Draw a project image (`asset:images/icon.png`) at (x, y), at its own size or at `width × height`.

#### Parameters

##### image

`string`

##### x

`number`

##### y

`number`

##### width?

`number`

##### height?

`number`

#### Returns

`void`

***

### fill()

```ts
fill(): void;
```

Defined in: [src/engine/ui/canvasContext.ts:55](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/canvasContext.ts#L55)

#### Returns

`void`

***

### fillRect()

```ts
fillRect(
   x, 
   y, 
   width, 
   height
): void;
```

Defined in: [src/engine/ui/canvasContext.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/canvasContext.ts#L46)

#### Parameters

##### x

`number`

##### y

`number`

##### width

`number`

##### height

`number`

#### Returns

`void`

***

### fillText()

```ts
fillText(
   text, 
   x, 
   y, 
   maxWidth?
): void;
```

Defined in: [src/engine/ui/canvasContext.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/canvasContext.ts#L57)

#### Parameters

##### text

`string`

##### x

`number`

##### y

`number`

##### maxWidth?

`number`

#### Returns

`void`

***

### lineTo()

```ts
lineTo(x, y): void;
```

Defined in: [src/engine/ui/canvasContext.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/canvasContext.ts#L50)

#### Parameters

##### x

`number`

##### y

`number`

#### Returns

`void`

***

### moveTo()

```ts
moveTo(x, y): void;
```

Defined in: [src/engine/ui/canvasContext.ts:49](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/canvasContext.ts#L49)

#### Parameters

##### x

`number`

##### y

`number`

#### Returns

`void`

***

### rect()

```ts
rect(
   x, 
   y, 
   width, 
   height
): void;
```

Defined in: [src/engine/ui/canvasContext.ts:53](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/canvasContext.ts#L53)

#### Parameters

##### x

`number`

##### y

`number`

##### width

`number`

##### height

`number`

#### Returns

`void`

***

### resetTransform()

```ts
resetTransform(): void;
```

Defined in: [src/engine/ui/canvasContext.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/canvasContext.ts#L43)

#### Returns

`void`

***

### restore()

```ts
restore(): void;
```

Defined in: [src/engine/ui/canvasContext.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/canvasContext.ts#L36)

Pop the last `save`d state; nothing when none is saved.

#### Returns

`void`

***

### rotate()

```ts
rotate(angle): void;
```

Defined in: [src/engine/ui/canvasContext.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/canvasContext.ts#L39)

Turn by `angle` radians, clockwise.

#### Parameters

##### angle

`number`

#### Returns

`void`

***

### save()

```ts
save(): void;
```

Defined in: [src/engine/ui/canvasContext.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/canvasContext.ts#L34)

Push the current state (styles and transform).

#### Returns

`void`

***

### scale()

```ts
scale(x, y): void;
```

Defined in: [src/engine/ui/canvasContext.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/canvasContext.ts#L40)

#### Parameters

##### x

`number`

##### y

`number`

#### Returns

`void`

***

### setTransform()

```ts
setTransform(
   a, 
   b, 
   c, 
   d, 
   e, 
   f
): void;
```

Defined in: [src/engine/ui/canvasContext.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/canvasContext.ts#L42)

Replace the transform: `x' = a·x + c·y + e`, `y' = b·x + d·y + f`.

#### Parameters

##### a

`number`

##### b

`number`

##### c

`number`

##### d

`number`

##### e

`number`

##### f

`number`

#### Returns

`void`

***

### stroke()

```ts
stroke(): void;
```

Defined in: [src/engine/ui/canvasContext.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/canvasContext.ts#L56)

#### Returns

`void`

***

### strokeRect()

```ts
strokeRect(
   x, 
   y, 
   width, 
   height
): void;
```

Defined in: [src/engine/ui/canvasContext.ts:47](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/canvasContext.ts#L47)

#### Parameters

##### x

`number`

##### y

`number`

##### width

`number`

##### height

`number`

#### Returns

`void`

***

### translate()

```ts
translate(x, y): void;
```

Defined in: [src/engine/ui/canvasContext.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/canvasContext.ts#L37)

#### Parameters

##### x

`number`

##### y

`number`

#### Returns

`void`
