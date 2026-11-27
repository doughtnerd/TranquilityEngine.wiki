# Interface: UIMediaEvent

Defined in: [src/engine/ui/media.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/media.ts#L52)

What an element's media listeners get.

## Properties

### target

```ts
readonly target: Component;
```

Defined in: [src/engine/ui/media.ts:55](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/media.ts#L55)

The element's component.

***

### type

```ts
readonly type: 
  | "error"
  | "play"
  | "playing"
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
  | "waiting"
  | "progress"
  | "emptied";
```

Defined in: [src/engine/ui/media.ts:53](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/media.ts#L53)
