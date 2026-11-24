# Interface: UIControlMapperText

Defined in: [src/engine/ui/controlMapper.ts:49](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L49)

The words a control mapper shows, for translating.

## Properties

### accessibility

```ts
accessibility: string;
```

Defined in: [src/engine/ui/controlMapper.ts:86](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L86)

The accessibility section's heading and rows; `{action}` is the action's display name.

***

### action

```ts
action: string;
```

Defined in: [src/engine/ui/controlMapper.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L52)

***

### bound

```ts
bound: string;
```

Defined in: [src/engine/ui/controlMapper.ts:65](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L65)

***

### canceled

```ts
canceled: string;
```

Defined in: [src/engine/ui/controlMapper.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L66)

***

### chord

```ts
chord: string;
```

Defined in: [src/engine/ui/controlMapper.ts:78](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L78)

Between a chord's controls ("Shift + B").

***

### conflict

```ts
conflict: string;
```

Defined in: [src/engine/ui/controlMapper.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L68)

`{control}` and `{actions}` are filled in.

***

### deadzone

```ts
deadzone: string;
```

Defined in: [src/engine/ui/controlMapper.ts:93](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L93)

***

### decrease

```ts
decrease: string;
```

Defined in: [src/engine/ui/controlMapper.ts:98](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L98)

A stepper's buttons.

***

### gamepad

```ts
gamepad: string;
```

Defined in: [src/engine/ui/controlMapper.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L51)

***

### holdToToggle

```ts
holdToToggle: string;
```

Defined in: [src/engine/ui/controlMapper.ts:89](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L89)

***

### increase

```ts
increase: string;
```

Defined in: [src/engine/ui/controlMapper.ts:99](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L99)

***

### invertY

```ts
invertY: string;
```

Defined in: [src/engine/ui/controlMapper.ts:87](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L87)

***

### keyboard

```ts
keyboard: string;
```

Defined in: [src/engine/ui/controlMapper.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L50)

***

### multiplier

```ts
multiplier: string;
```

Defined in: [src/engine/ui/controlMapper.ts:101](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L101)

Stepper values: `{value}` is the number.

***

### none

```ts
none: string;
```

Defined in: [src/engine/ui/controlMapper.ts:64](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L64)

No binding for that device.

***

### noPlayer

```ts
noPlayer: string;
```

Defined in: [src/engine/ui/controlMapper.ts:74](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L74)

***

### off

```ts
off: string;
```

Defined in: [src/engine/ui/controlMapper.ts:96](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L96)

***

### on

```ts
on: string;
```

Defined in: [src/engine/ui/controlMapper.ts:95](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L95)

A toggle's value.

***

### parts

```ts
parts: Record<string, string>;
```

Defined in: [src/engine/ui/controlMapper.ts:76](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L76)

Part names of composite bindings, after the action's name ("Move Up").

***

### percent

```ts
percent: string;
```

Defined in: [src/engine/ui/controlMapper.ts:103](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L103)

***

### pressButton

```ts
pressButton: string;
```

Defined in: [src/engine/ui/controlMapper.ts:59](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L59)

***

### pressChordButton

```ts
pressChordButton: string;
```

Defined in: [src/engine/ui/controlMapper.ts:81](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L81)

***

### pressChordKey

```ts
pressChordKey: string;
```

Defined in: [src/engine/ui/controlMapper.ts:80](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L80)

In a chord's cell being rebound.

***

### pressKey

```ts
pressKey: string;
```

Defined in: [src/engine/ui/controlMapper.ts:58](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L58)

In the cell being rebound.

***

### repeat

```ts
repeat: string;
```

Defined in: [src/engine/ui/controlMapper.ts:90](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L90)

***

### repeatDelay

```ts
repeatDelay: string;
```

Defined in: [src/engine/ui/controlMapper.ts:91](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L91)

***

### repeatInterval

```ts
repeatInterval: string;
```

Defined in: [src/engine/ui/controlMapper.ts:92](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L92)

***

### reset

```ts
reset: string;
```

Defined in: [src/engine/ui/controlMapper.ts:55](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L55)

***

### resetDone

```ts
resetDone: string;
```

Defined in: [src/engine/ui/controlMapper.ts:71](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L71)

***

### save

```ts
save: string;
```

Defined in: [src/engine/ui/controlMapper.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L56)

***

### saved

```ts
saved: string;
```

Defined in: [src/engine/ui/controlMapper.ts:72](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L72)

***

### saveFailed

```ts
saveFailed: string;
```

Defined in: [src/engine/ui/controlMapper.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L73)

***

### seconds

```ts
seconds: string;
```

Defined in: [src/engine/ui/controlMapper.ts:102](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L102)

***

### sensitivity

```ts
sensitivity: string;
```

Defined in: [src/engine/ui/controlMapper.ts:88](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L88)

***

### unbind

```ts
unbind: string;
```

Defined in: [src/engine/ui/controlMapper.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L54)

The button that unbinds the focused cell, or the one last focused.

***

### unbound

```ts
unbound: string;
```

Defined in: [src/engine/ui/controlMapper.ts:70](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L70)

After unbinding; `{action}` is filled in.

***

### waitingButton

```ts
waitingButton: string;
```

Defined in: [src/engine/ui/controlMapper.ts:62](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L62)

***

### waitingChordButton

```ts
waitingChordButton: string;
```

Defined in: [src/engine/ui/controlMapper.ts:84](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L84)

***

### waitingChordKey

```ts
waitingChordKey: string;
```

Defined in: [src/engine/ui/controlMapper.ts:83](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L83)

The status line while waiting for a chord; `{cancel}` is the cancel key's label.

***

### waitingKey

```ts
waitingKey: string;
```

Defined in: [src/engine/ui/controlMapper.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L61)

The status line while waiting; `{cancel}` is the cancel key's label.
