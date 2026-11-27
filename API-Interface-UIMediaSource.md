# Interface: UIMediaSource

Defined in: [src/engine/ui/media.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/media.ts#L23)

The `HTMLMediaElement` members a UI media element uses (an `HTMLVideoElement` or `HTMLAudioElement` has them all).

## Properties

### currentTime

```ts
currentTime: number;
```

Defined in: [src/engine/ui/media.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/media.ts#L26)

***

### duration

```ts
readonly duration: number;
```

Defined in: [src/engine/ui/media.ts:27](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/media.ts#L27)

***

### ended

```ts
readonly ended: boolean;
```

Defined in: [src/engine/ui/media.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/media.ts#L29)

***

### loop

```ts
loop: boolean;
```

Defined in: [src/engine/ui/media.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/media.ts#L32)

***

### muted

```ts
muted: boolean;
```

Defined in: [src/engine/ui/media.ts:31](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/media.ts#L31)

***

### paused

```ts
readonly paused: boolean;
```

Defined in: [src/engine/ui/media.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/media.ts#L28)

***

### playbackRate

```ts
playbackRate: number;
```

Defined in: [src/engine/ui/media.ts:33](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/media.ts#L33)

***

### readyState?

```ts
readonly readyState?: number;
```

Defined in: [src/engine/ui/media.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/media.ts#L34)

***

### seeking?

```ts
readonly seeking?: boolean;
```

Defined in: [src/engine/ui/media.ts:35](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/media.ts#L35)

***

### src?

```ts
src?: string;
```

Defined in: [src/engine/ui/media.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/media.ts#L39)

***

### videoHeight?

```ts
readonly videoHeight?: number;
```

Defined in: [src/engine/ui/media.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/media.ts#L38)

***

### videoWidth?

```ts
readonly videoWidth?: number;
```

Defined in: [src/engine/ui/media.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/media.ts#L37)

Video: the frame's size in pixels (0 before its metadata).

***

### volume

```ts
volume: number;
```

Defined in: [src/engine/ui/media.ts:30](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/media.ts#L30)

## Methods

### addEventListener()

```ts
addEventListener(type, listener): void;
```

Defined in: [src/engine/ui/media.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/media.ts#L40)

#### Parameters

##### type

`string`

##### listener

(`event`) => `void`

#### Returns

`void`

***

### pause()

```ts
pause(): void;
```

Defined in: [src/engine/ui/media.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/media.ts#L25)

#### Returns

`void`

***

### play()

```ts
play(): void | Promise<void>;
```

Defined in: [src/engine/ui/media.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/media.ts#L24)

#### Returns

`void` \| `Promise`\<`void`\>

***

### removeEventListener()

```ts
removeEventListener(type, listener): void;
```

Defined in: [src/engine/ui/media.ts:41](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/media.ts#L41)

#### Parameters

##### type

`string`

##### listener

(`event`) => `void`

#### Returns

`void`
