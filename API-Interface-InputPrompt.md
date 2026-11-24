# Interface: InputPrompt

Defined in: [src/engine/input/prompts.ts:13](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/prompts.ts#L13)

What a prompt shows.

## Properties

### context

```ts
readonly context: string;
```

Defined in: [src/engine/input/prompts.ts:30](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/prompts.ts#L30)

The context whose mapping it shows (`RebindOptions.context`).

***

### controls

```ts
readonly controls: readonly string[];
```

Defined in: [src/engine/input/prompts.ts:17](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/prompts.ts#L17)

The mapping's controls (several for a composite: up, down, left, right).

***

### family

```ts
readonly family: DeviceFamily;
```

Defined in: [src/engine/input/prompts.ts:15](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/prompts.ts#L15)

The family it's named for.

***

### icons

```ts
readonly icons: readonly string[];
```

Defined in: [src/engine/input/prompts.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/prompts.ts#L22)

An icon key for each control: `<family>/<control>`, e.g. `xbox/buttonSouth`, `keyboard/space`.

***

### label

```ts
readonly label: string;
```

Defined in: [src/engine/input/prompts.ts:20](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/prompts.ts#L20)

***

### labels

```ts
readonly labels: readonly string[];
```

Defined in: [src/engine/input/prompts.ts:19](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/prompts.ts#L19)

A label for each control, and all of them joined ("W/S/A/D").

***

### parts

```ts
readonly parts: readonly string[];
```

Defined in: [src/engine/input/prompts.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/prompts.ts#L28)

The rebind part of each control (`RebindOptions.part`): `control` for a single control, `up`,
`down`, `left`, `right` for a d-pad composite, `negative`, `positive` for an axis composite,
`modifier0`… then `control` for a chord.
