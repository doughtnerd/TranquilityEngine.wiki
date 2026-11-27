# Type Alias: UIWhiteSpaceCollapse

```ts
type UIWhiteSpaceCollapse = "collapse" | "preserve" | "preserve-breaks" | "break-spaces";
```

Defined in: [src/engine/ui/components.ts:53](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L53)

ADR 0432: how a text's spaces and line breaks show (CSS `white-space-collapse`): `collapse` (HTML's default: runs of
spaces, tabs and line breaks are one space), `preserve` (kept as written), `preserve-breaks` (line breaks kept, spaces
collapsed), `break-spaces` (kept, and spaces at the end of a line take room there and may wrap).
