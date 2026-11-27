# Interface: UIControlMapperText

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L54)

## Properties

### accessibility

```ts
accessibility: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:91](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L91)

The accessibility section's heading and rows; `{action}` is the action's display name.

***

### action

```ts
action: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L57)

***

### bound

```ts
bound: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:70](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L70)

***

### canceled

```ts
canceled: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:71](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L71)

***

### chord

```ts
chord: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:83](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L83)

Between a chord's controls ("Shift + B").

***

### conflict

```ts
conflict: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L73)

`{control}` and `{actions}` are filled in.

***

### deadzone

```ts
deadzone: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:98](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L98)

***

### decrease

```ts
decrease: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:103](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L103)

A stepper's buttons.

***

### gamepad

```ts
gamepad: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L56)

***

### holdToToggle

```ts
holdToToggle: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:94](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L94)

***

### increase

```ts
increase: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:104](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L104)

***

### invertY

```ts
invertY: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:92](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L92)

***

### keyboard

```ts
keyboard: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:55](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L55)

***

### multiplier

```ts
multiplier: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:106](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L106)

Stepper values: `{value}` is the number.

***

### none

```ts
none: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:69](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L69)

No binding for that device.

***

### noPlayer

```ts
noPlayer: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:79](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L79)

***

### off

```ts
off: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:101](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L101)

***

### on

```ts
on: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:100](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L100)

A toggle's value.

***

### parts

```ts
parts: Record<string, string>;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:81](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L81)

Part names of composite bindings, after the action's name ("Move Up").

***

### percent

```ts
percent: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:108](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L108)

***

### pressButton

```ts
pressButton: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:64](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L64)

***

### pressChordButton

```ts
pressChordButton: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:86](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L86)

***

### pressChordKey

```ts
pressChordKey: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:85](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L85)

In a chord's cell being rebound.

***

### pressKey

```ts
pressKey: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:63](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L63)

In the cell being rebound.

***

### repeat

```ts
repeat: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:95](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L95)

***

### repeatDelay

```ts
repeatDelay: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:96](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L96)

***

### repeatInterval

```ts
repeatInterval: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:97](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L97)

***

### reset

```ts
reset: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:60](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L60)

***

### resetDone

```ts
resetDone: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:76](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L76)

***

### save

```ts
save: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L61)

***

### saved

```ts
saved: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:77](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L77)

***

### saveFailed

```ts
saveFailed: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:78](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L78)

***

### seconds

```ts
seconds: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:107](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L107)

***

### sensitivity

```ts
sensitivity: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:93](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L93)

***

### unbind

```ts
unbind: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:59](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L59)

The button that unbinds the focused cell, or the one last focused.

***

### unbound

```ts
unbound: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:75](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L75)

After unbinding; `{action}` is filled in.

***

### waitingButton

```ts
waitingButton: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L67)

***

### waitingChordButton

```ts
waitingChordButton: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:89](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L89)

***

### waitingChordKey

```ts
waitingChordKey: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:88](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L88)

The status line while waiting for a chord; `{cancel}` is the cancel key's label.

***

### waitingKey

```ts
waitingKey: string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L66)

The status line while waiting; `{cancel}` is the cancel key's label.
