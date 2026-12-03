# Interface: UIControlMapperCell

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:63](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L63)

One binding cell: what it shows and the button that rebinds it.

## Properties

### action

```ts
readonly action: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:65](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L65)

The action of the cell's row.

***

### adds

```ts
readonly adds: boolean;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:74](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L74)

True when the action has no binding for this device: rebinding the cell adds one.

***

### button

```ts
readonly button: UIButton;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:80](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L80)

The button: click it (or focus it and press Enter, Space or the south button) to rebind; focus it and press Delete or Backspace to unbind.

***

### chord

```ts
readonly chord: boolean;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:76](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L76)

A chord (modifiers and a main control): its rebind takes the controls pressed together.

***

### conflict

```ts
readonly conflict: boolean;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:78](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L78)

True when another listed action's binding for this device uses the same control.

***

### device

```ts
readonly device: UIControlMapperDevice;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L66)

***

### icons

```ts
readonly icons: readonly string[];
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:70](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L70)

The glyphs' icon keys.

***

### label

```ts
readonly label: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L68)

The control's label ("Space", "A", "Shift+B"), or the `none` text when the device has no binding.

***

### part

```ts
readonly part: string | null;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:72](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L72)

The rebind part (`control`, `up`…), or null when there's no binding to rebind.
