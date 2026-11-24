# Type Alias: UITextAlign

```ts
type UITextAlign = "start" | "end" | "left" | "center" | "right" | "justify";
```

Defined in: [src/engine/ui/components.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L32)

`start` and `end` follow the text direction of the current language (ADR 0356 §5): `start` is the left edge in
left-to-right languages and the right edge in right-to-left ones.
