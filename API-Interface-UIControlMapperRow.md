# Interface: UIControlMapperRow

Defined in: [src/engine/ui/controlMapper.ts:174](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L174)

One row: an action, or one part of a composite binding (Move Up, Move Down…).

## Properties

### action

```ts
readonly action: string;
```

Defined in: [src/engine/ui/controlMapper.ts:175](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L175)

***

### gamepad

```ts
readonly gamepad: UIControlMapperCell | null;
```

Defined in: [src/engine/ui/controlMapper.ts:180](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L180)

***

### keyboard

```ts
readonly keyboard: UIControlMapperCell | null;
```

Defined in: [src/engine/ui/controlMapper.ts:179](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L179)

***

### label

```ts
readonly label: string;
```

Defined in: [src/engine/ui/controlMapper.ts:178](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L178)

***

### part

```ts
readonly part: string | null;
```

Defined in: [src/engine/ui/controlMapper.ts:177](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L177)

The composite part the row is for (`up`, `negative`…), or null.
