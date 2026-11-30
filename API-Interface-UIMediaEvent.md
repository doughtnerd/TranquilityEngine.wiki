# Interface: UIMediaEvent

Defined in: [src/engine/ui/media.ts:53](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/media.ts#L53)

What an element's media listeners get.

## Properties

### target

```ts
readonly target: Component;
```

Defined in: [src/engine/ui/media.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/media.ts#L56)

The element's component.

***

### type

```ts
readonly type: 
  | "waiting"
  | "playing"
  | "error"
  | "play"
  | "pause"
  | "ended"
  | "timeupdate"
  | "durationchange"
  | "loadedmetadata"
  | "loadeddata"
  | "canplay"
  | "canplaythrough"
  | "volumechange"
  | "ratechange"
  | "seeking"
  | "seeked"
  | "progress"
  | "emptied";
```

Defined in: [src/engine/ui/media.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/media.ts#L54)
