# Interface: UIControlMapperText

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:6](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L6)

The control mapper's words (ADR 0337, 0531): the texts it shows, which a game changes to translate it, and the
string handling its fields need (filling `{name}` templates, title-casing action names, reading comma lists).

## Properties

### accessibility

```ts
accessibility: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:47](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L47)

The accessibility section's heading and rows; `{action}` is the action's display name.

***

### action

```ts
action: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:9](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L9)

***

### bound

```ts
bound: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L24)

***

### canceled

```ts
canceled: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L25)

***

### chord

```ts
chord: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L39)

Between a chord's controls ("Shift + B").

***

### conflict

```ts
conflict: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:27](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L27)

`{control}` and `{actions}` are filled in.

***

### deadzone

```ts
deadzone: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L54)

***

### decrease

```ts
decrease: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:59](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L59)

A stepper's buttons.

***

### gamepad

```ts
gamepad: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:8](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L8)

***

### holdToToggle

```ts
holdToToggle: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L50)

***

### increase

```ts
increase: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:60](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L60)

***

### invertY

```ts
invertY: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L48)

***

### keyboard

```ts
keyboard: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:7](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L7)

***

### multiplier

```ts
multiplier: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:62](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L62)

Stepper values: `{value}` is the number.

***

### none

```ts
none: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L23)

No binding for that device.

***

### noPlayer

```ts
noPlayer: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:35](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L35)

***

### off

```ts
off: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L57)

***

### on

```ts
on: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L56)

A toggle's value.

***

### parts

```ts
parts: Record<string, string>;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L37)

Part names of composite bindings, after the action's name ("Move Up").

***

### percent

```ts
percent: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:64](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L64)

***

### pressButton

```ts
pressButton: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:18](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L18)

***

### pressChordButton

```ts
pressChordButton: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L42)

***

### pressChordKey

```ts
pressChordKey: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:41](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L41)

In a chord's cell being rebound.

***

### pressKey

```ts
pressKey: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:17](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L17)

In the cell being rebound.

***

### repeat

```ts
repeat: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L51)

***

### repeatDelay

```ts
repeatDelay: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L52)

***

### repeatInterval

```ts
repeatInterval: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:53](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L53)

***

### reset

```ts
reset: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:12](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L12)

***

### resetAction

```ts
resetAction: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:14](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L14)

A row's button resetting the action's bindings to the defaults (ADR 0656).

***

### resetActionDone

```ts
resetActionDone: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L32)

After a row's reset; `{action}` is filled in.

***

### resetDone

```ts
resetDone: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:30](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L30)

***

### save

```ts
save: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:15](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L15)

***

### saved

```ts
saved: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:33](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L33)

***

### saveFailed

```ts
saveFailed: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L34)

***

### seconds

```ts
seconds: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:63](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L63)

***

### sensitivity

```ts
sensitivity: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:49](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L49)

***

### unbind

```ts
unbind: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:11](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L11)

The button that unbinds the focused cell, or the one last focused.

***

### unbound

```ts
unbound: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L29)

After unbinding; `{action}` is filled in.

***

### waitingButton

```ts
waitingButton: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:21](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L21)

***

### waitingChordButton

```ts
waitingChordButton: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:45](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L45)

***

### waitingChordKey

```ts
waitingChordKey: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:44](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L44)

The status line while waiting for a chord; `{cancel}` is the cancel key's label.

***

### waitingKey

```ts
waitingKey: string;
```

Defined in: [src/plugins/ui/runtime/controlMapper/text.ts:20](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/controlMapper/text.ts#L20)

The status line while waiting; `{cancel}` is the cancel key's label.
