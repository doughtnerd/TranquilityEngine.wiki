# Interface: UIControlMapperCell

Defined in: [src/engine/ui/controlMapper.ts:153](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L153)

One binding cell: what it shows and the button that rebinds it.

## Properties

### action

```ts
readonly action: string;
```

Defined in: [src/engine/ui/controlMapper.ts:155](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L155)

The action of the cell's row.

***

### adds

```ts
readonly adds: boolean;
```

Defined in: [src/engine/ui/controlMapper.ts:164](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L164)

True when the action has no binding for this device: rebinding the cell adds one.

***

### button

```ts
readonly button: UIButton;
```

Defined in: [src/engine/ui/controlMapper.ts:170](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L170)

The button: click it (or focus it and press Enter, Space or the south button) to rebind; focus it and press Delete or Backspace to unbind.

***

### chord

```ts
readonly chord: boolean;
```

Defined in: [src/engine/ui/controlMapper.ts:166](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L166)

A chord (modifiers and a main control): its rebind takes the controls pressed together.

***

### conflict

```ts
readonly conflict: boolean;
```

Defined in: [src/engine/ui/controlMapper.ts:168](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L168)

True when another listed action's binding for this device uses the same control.

***

### device

```ts
readonly device: UIControlMapperDevice;
```

Defined in: [src/engine/ui/controlMapper.ts:156](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L156)

***

### icons

```ts
readonly icons: readonly string[];
```

Defined in: [src/engine/ui/controlMapper.ts:160](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L160)

The glyphs' icon keys.

***

### label

```ts
readonly label: string;
```

Defined in: [src/engine/ui/controlMapper.ts:158](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L158)

The control's label ("Space", "A", "Shift+B"), or the `none` text when the device has no binding.

***

### part

```ts
readonly part: string | null;
```

Defined in: [src/engine/ui/controlMapper.ts:162](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L162)

The rebind part (`control`, `up`…), or null when there's no binding to rebind.
