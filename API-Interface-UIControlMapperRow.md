# Interface: UIControlMapperRow

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:179](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L179)

One row: an action, or one part of a composite binding (Move Up, Move Down…).

## Properties

### action

```ts
readonly action: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:180](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L180)

***

### gamepad

```ts
readonly gamepad: UIControlMapperCell | null;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:185](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L185)

***

### keyboard

```ts
readonly keyboard: UIControlMapperCell | null;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:184](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L184)

***

### label

```ts
readonly label: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:183](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L183)

***

### part

```ts
readonly part: string | null;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:182](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L182)

The composite part the row is for (`up`, `negative`…), or null.
