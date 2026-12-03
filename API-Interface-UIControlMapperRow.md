# Interface: UIControlMapperRow

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:84](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L84)

One row: an action, or one part of a composite binding (Move Up, Move Down…).

## Properties

### action

```ts
readonly action: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:85](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L85)

***

### gamepad

```ts
readonly gamepad: UIControlMapperCell | null;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:90](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L90)

***

### keyboard

```ts
readonly keyboard: UIControlMapperCell | null;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:89](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L89)

***

### label

```ts
readonly label: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:88](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L88)

***

### part

```ts
readonly part: string | null;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:87](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L87)

The composite part the row is for (`up`, `negative`…), or null.

***

### reset

```ts
readonly reset: UIButton | null;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:92](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L92)

The button that resets the action's bindings to its defaults (`PlayerInput.resetBindings(action)`, ADR 0656): on the action's first row only, else null. Focusable, like the cells.
