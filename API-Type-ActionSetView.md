# Type Alias: ActionSetView\<Spec\>

```ts
type ActionSetView<Spec> = DataView<FieldsOf<Spec>> & ActionReader<keyof Spec & string>;
```

Defined in: [src/engine/input/actions.ts:149](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L149)

## Type Parameters

### Spec

`Spec` *extends* `ActionSpec`
