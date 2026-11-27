# Interface: UIControlMapperCell

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:158](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L158)

One binding cell: what it shows and the button that rebinds it.

## Properties

### action

```ts
readonly action: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:160](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L160)

The action of the cell's row.

***

### adds

```ts
readonly adds: boolean;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:169](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L169)

True when the action has no binding for this device: rebinding the cell adds one.

***

### button

```ts
readonly button: UIButton;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:175](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L175)

The button: click it (or focus it and press Enter, Space or the south button) to rebind; focus it and press Delete or Backspace to unbind.

***

### chord

```ts
readonly chord: boolean;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:171](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L171)

A chord (modifiers and a main control): its rebind takes the controls pressed together.

***

### conflict

```ts
readonly conflict: boolean;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:173](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L173)

True when another listed action's binding for this device uses the same control.

***

### device

```ts
readonly device: UIControlMapperDevice;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:161](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L161)

***

### icons

```ts
readonly icons: readonly string[];
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:165](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L165)

The glyphs' icon keys.

***

### label

```ts
readonly label: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:163](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L163)

The control's label ("Space", "A", "Shift+B"), or the `none` text when the device has no binding.

***

### part

```ts
readonly part: string | null;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:167](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L167)

The rebind part (`control`, `up`…), or null when there's no binding to rebind.
