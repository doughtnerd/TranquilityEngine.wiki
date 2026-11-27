# Interface: UIControlMapperSetting

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:192](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L192)

One accessibility row: a toggle (On/Off) or a stepper (− value +).

## Properties

### action

```ts
readonly action: string | null;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:195](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L195)

The action it's for (invert Y, sensitivity, hold-to-toggle), or null.

***

### decrease

```ts
readonly decrease: UIButton | null;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:204](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L204)

A stepper's buttons, or null for a toggle.

***

### enabled

```ts
readonly enabled: boolean;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:200](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L200)

False for the repeat steppers while repeat is off.

***

### increase

```ts
readonly increase: UIButton | null;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:205](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L205)

***

### label

```ts
readonly label: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:196](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L196)

***

### setting

```ts
readonly setting: UIControlMapperSettingKind;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:193](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L193)

***

### toggle

```ts
readonly toggle: UIButton | null;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:202](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L202)

A toggle's button, or null for a stepper. These buttons are focusable, like the cells.

***

### value

```ts
readonly value: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:198](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L198)

What it shows: the `on` or `off` text, or the stepper's value ("1.5×", "0.4 s", "15%").
