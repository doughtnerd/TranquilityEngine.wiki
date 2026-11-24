# Variable: InputGlyphs

```ts
const InputGlyphs: object;
```

Defined in: [src/engine/input/glyphs.ts:345](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/glyphs.ts#L345)

The engine's default button glyphs (ADR 0337), for the icon keys prompts give.

```ts
const prompt = this.input.prompt("jump")!;
hint.getComponent(UIImage)!.image = InputGlyphs.get(prompt.icons[0])!.asset;
```

## Type Declaration

### get()

```ts
get(icon): InputGlyph | null;
```

The glyph for an icon key (`xbox/buttonSouth`, `keyboard/space`, `pointer/button0`), or null for a key outside the set.

#### Parameters

##### icon

`string`

#### Returns

[`InputGlyph`](API-Interface-InputGlyph) \| `null`

### of()

```ts
of(prompt): InputGlyph[];
```

The glyphs of a prompt's controls, in order (those outside the set left out).

#### Parameters

##### prompt

[`InputPrompt`](API-Interface-InputPrompt)

#### Returns

[`InputGlyph`](API-Interface-InputGlyph)[]
