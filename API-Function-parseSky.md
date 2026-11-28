# Function: parseSky()

```ts
function parseSky(raw, path?): object;
```

Defined in: [src/engine/sky/skyFormat.ts:186](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L186)

Read a sky asset. Unknown keys are ignored; bad values read as defaults with a warning. Throws
nothing: a file that isn't a sky at all reads as the default sky with an error problem.

## Parameters

### raw

`unknown`

### path?

`string` = `"sky"`

## Returns

`object`

### problems

```ts
problems: SkyProblem[];
```

### settings

```ts
settings: SkySettings;
```
