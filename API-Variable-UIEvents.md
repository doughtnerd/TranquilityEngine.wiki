# Variable: UIEvents

```ts
const UIEvents: BufferDef<UIEvent>;
```

Defined in: [src/engine/ui/UIDocument.ts:78](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L78)

The frame's UI events from documents (ADR 0077), for systems: clicks, changes, submits and hovers
(the pointer moving onto a button), as the UI core recorded them (ADR 0309); focus and blur (the
pointer or keyboard and gamepad navigation moving focus) and cancel (on the document's root, ADR
0340). Filled right after UI input routing, before behaviors' `update`; cleared at the end of the frame.
