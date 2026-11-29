# Interface: UIControlMapperCell

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:62](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L62)

One binding cell: what it shows and the button that rebinds it.

## Properties

### action

```ts
readonly action: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:64](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L64)

The action of the cell's row.

***

### adds

```ts
readonly adds: boolean;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L73)

True when the action has no binding for this device: rebinding the cell adds one.

***

### button

```ts
readonly button: UIButton;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:79](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L79)

The button: click it (or focus it and press Enter, Space or the south button) to rebind; focus it and press Delete or Backspace to unbind.

***

### chord

```ts
readonly chord: boolean;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:75](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L75)

A chord (modifiers and a main control): its rebind takes the controls pressed together.

***

### conflict

```ts
readonly conflict: boolean;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:77](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L77)

True when another listed action's binding for this device uses the same control.

***

### device

```ts
readonly device: UIControlMapperDevice;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:65](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L65)

***

### icons

```ts
readonly icons: readonly string[];
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:69](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L69)

The glyphs' icon keys.

***

### label

```ts
readonly label: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L67)

The control's label ("Space", "A", "Shift+B"), or the `none` text when the device has no binding.

***

### part

```ts
readonly part: string | null;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:71](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L71)

The rebind part (`control`, `up`…), or null when there's no binding to rebind.
