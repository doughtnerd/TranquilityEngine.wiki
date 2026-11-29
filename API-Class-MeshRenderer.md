# Class: MeshRenderer

Defined in: [src/engine/render/components.ts:344](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L344)

Draws a mesh with a material (ADR 0043, 0044). `mesh` is a model asset (`asset:models/robot.fbx`
draws all its meshes, `asset:models/robot.fbx#Body` one of them) or a built-in mesh
(`builtin:cube`, `sphere`, `capsule`, `cylinder`, `plane`, `quad`). Meshes are lit by the
World's Lights; a World with no Light gets a default sun and ambient light.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new MeshRenderer(): MeshRenderer;
```

#### Returns

`MeshRenderer`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### castShadows

```ts
castShadows: boolean = true;
```

Defined in: [src/engine/render/components.ts:359](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L359)

Cast shadows from Lights with `castShadows` on.

***

### material

```ts
material: string = "";
```

Defined in: [src/engine/render/components.ts:350](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L350)

A material asset (`asset:materials/wood.material.json`). Empty: the model's own materials,
or the default material (white, lit) for meshes without one.

***

### materials

```ts
materials: string[] = [];
```

Defined in: [src/engine/render/components.ts:357](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L357)

A material asset per material slot (ADR 0089), drawn in place of `material` for that slot.
The slots are the model's own materials, in the order its meshes first use them (a built-in
mesh has one); an empty entry, or none, leaves the slot to `material`, then to the model's
import settings, then to the model's own material.

***

### mesh

```ts
mesh: string = "builtin:cube";
```

Defined in: [src/engine/render/components.ts:345](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L345)

***

### receiveShadows

```ts
receiveShadows: boolean = true;
```

Defined in: [src/engine/render/components.ts:361](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L361)

Show shadows cast onto it.

***

### variant

```ts
variant: string = "";
```

Defined in: [src/engine/render/components.ts:367](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L367)

The model's material variant to draw (glTF `KHR_materials_variants`, ADR 0118), by name; empty
draws the file's default materials. It changes only slots drawing the model's own material: a
slot with a material asset keeps it. The choices are `variants`.

## Accessors

### enabled

#### Get Signature

```ts
get enabled(): boolean;
```

Defined in: [src/engine/core/Component.ts:62](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L62)

##### Returns

`boolean`

#### Set Signature

```ts
set enabled(value): void;
```

Defined in: [src/engine/core/Component.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L66)

##### Parameters

###### value

`boolean`

##### Returns

`void`

#### Inherited from

[`Component`](API-Class-Component).[`enabled`](API-Class-Component#enabled)

***

### gameObject

#### Get Signature

```ts
get gameObject(): GameObject;
```

Defined in: [src/engine/core/Component.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L42)

Unity-style alias for `node`.

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`Component`](API-Class-Component).[`gameObject`](API-Class-Component#gameobject)

***

### isActiveAndEnabled

#### Get Signature

```ts
get isActiveAndEnabled(): boolean;
```

Defined in: [src/engine/core/Component.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L73)

True when enabled, the node is active in the hierarchy, and the node is in a loaded world.

##### Returns

`boolean`

#### Inherited from

[`Component`](API-Class-Component).[`isActiveAndEnabled`](API-Class-Component#isactiveandenabled)

***

### materialInstance

#### Get Signature

```ts
get materialInstance(): Material;
```

Defined in: [src/engine/render/components.ts:443](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L443)

Slot 0's own Material (Unity's `renderer.material`; `getMaterialInstance(0)`).

##### Returns

[`Material`](API-Class-Material)

***

### node

#### Get Signature

```ts
get node(): GameObject;
```

Defined in: [src/engine/core/Component.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L37)

The node this component is on.

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`Component`](API-Class-Component).[`node`](API-Class-Component#node)

***

### owner

#### Get Signature

```ts
get owner(): GameObject;
```

Defined in: [src/engine/core/Component.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L50)

The node this component acts for: the node itself when attached directly, or the parent
node when this component lives on a component node (ADR 0009).

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`Component`](API-Class-Component).[`owner`](API-Class-Component#owner)

***

### sharedMaterial

#### Get Signature

```ts
get sharedMaterial(): Material | null;
```

Defined in: [src/engine/render/components.ts:434](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L434)

The Material slot 0 draws (`getSharedMaterial(0)`); assigning sets slot 0 (`setSharedMaterial(0, m)`). A renderer without material slots has only slot 0, drawn by every mesh.

##### Returns

[`Material`](API-Class-Material) \| `null`

#### Set Signature

```ts
set sharedMaterial(m): void;
```

Defined in: [src/engine/render/components.ts:438](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L438)

##### Parameters

###### m

[`Material`](API-Class-Material) \| `null`

##### Returns

`void`

***

### sharedMaterials

#### Get Signature

```ts
get sharedMaterials(): (Material | null)[];
```

Defined in: [src/engine/render/components.ts:452](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L452)

Every slot's Material (Unity's `sharedMaterials`): slot 0, then the slots `materials` lists or
Materials were assigned to. The model decides how many slots it has (ADR 0089); a slot past the
list draws `material`.

##### Returns

([`Material`](API-Class-Material) \| `null`)[]

#### Set Signature

```ts
set sharedMaterials(ms): void;
```

Defined in: [src/engine/render/components.ts:457](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L457)

##### Parameters

###### ms

readonly ([`Material`](API-Class-Material) \| `null`)[]

##### Returns

`void`

***

### time

#### Get Signature

```ts
get time(): Readonly<TimeState>;
```

Defined in: [src/engine/core/Component.ts:98](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L98)

This component's World's clock (ADR 0032): the same values as `Time`, but safe to read
outside the World's frame too (after an `await`, say).

##### Returns

`Readonly`\<[`TimeState`](API-Interface-TimeState)\>

#### Inherited from

[`Component`](API-Class-Component).[`time`](API-Class-Component#time)

***

### transform

#### Get Signature

```ts
get transform(): Transform;
```

Defined in: [src/engine/core/Component.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L56)

The Transform of the node this component is on, if it has one.

##### Returns

[`Transform`](API-Class-Transform)

#### Inherited from

[`Component`](API-Class-Component).[`transform`](API-Class-Component#transform)

***

### variants

#### Get Signature

```ts
get variants(): readonly string[];
```

Defined in: [src/engine/render/components.ts:370](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L370)

The names of the material variants the model offers (ADR 0118): empty until it has loaded, or for a model without variants.

##### Returns

readonly `string`[]

***

### world

#### Get Signature

```ts
get world(): WorldHandle;
```

Defined in: [src/engine/core/Component.ts:87](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L87)

A handle on this component's World (ADR 0132): the same one `Engine.findWorld` returns. Load
a scene into it, pause, connect or destroy it: `this.world.loadScene("scenes/level2.scene.json")`.
Throws for a World no Engine owns.

##### Returns

[`WorldHandle`](API-Interface-WorldHandle)

#### Inherited from

[`Component`](API-Class-Component).[`world`](API-Class-Component#world)

## Methods

### clearMaterialProperties()

```ts
clearMaterialProperties(slot?): void;
```

Defined in: [src/engine/render/components.ts:523](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L523)

Go back to the material's own values for every property (of the slot `slot`, or, without it, the whole renderer's).

#### Parameters

##### slot?

`number`

#### Returns

`void`

***

### clearMaterialProperty()

```ts
clearMaterialProperty(name, slot?): void;
```

Defined in: [src/engine/render/components.ts:511](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L511)

Go back to the material's own value for one property.

#### Parameters

##### name

`string`

##### slot?

`number`

#### Returns

`void`

***

### getMaterialInstance()

```ts
getMaterialInstance(slot?): Material;
```

Defined in: [src/engine/render/components.ts:424](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L424)

Slot `slot`'s own Material (Unity's `renderer.materials[i]`, ADR 0107): made on first access as a
copy of the slot's shared Material (its values at that moment), then kept. It draws apart from the
instanced batch of its mesh. A slot without a material asset gets an instance of the default lit material.

#### Parameters

##### slot?

`number` = `0`

#### Returns

[`Material`](API-Class-Material)

***

### getMaterialProperty()

```ts
getMaterialProperty(name, slot?): 
  | MaterialPropertyValue
  | undefined;
```

Defined in: [src/engine/render/components.ts:506](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L506)

The value set with `setMaterialProperty`, or undefined when the material's own value is used.

#### Parameters

##### name

`string`

##### slot?

`number`

#### Returns

  \| [`MaterialPropertyValue`](API-Type-MaterialPropertyValue)
  \| `undefined`

***

### getSharedMaterial()

```ts
getSharedMaterial(slot?): Material | null;
```

Defined in: [src/engine/render/components.ts:405](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L405)

The Material slot `slot` draws (ADR 0107): its material asset's shared Material (changing it
changes every renderer drawing that asset), or a Material assigned to the slot. Null when the slot
has no material asset (the model's own material).

#### Parameters

##### slot?

`number` = `0`

#### Returns

[`Material`](API-Class-Material) \| `null`

***

### instantiate()

```ts
instantiate(prefabPath, options?): GameObject;
```

Defined in: [src/engine/core/Component.ts:108](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L108)

Instantiate a prefab in this component's World (ADR 0034), like `GameObject.instantiate`.
Use it in code that may run after an `await`: by then the frame is over and the current World
is the Engine's default one, which may not be this component's. A `parent` from another
World throws.

#### Parameters

##### prefabPath

`string`

##### options?

[`InstantiateOptions`](API-Interface-InstantiateOptions) = `{}`

#### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`Component`](API-Class-Component).[`instantiate`](API-Class-Component#instantiate)

***

### setMaterialProperty()

```ts
setMaterialProperty(
   name, 
   value, 
   slot?
): void;
```

Defined in: [src/engine/render/components.ts:492](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L492)

Override one of the material's properties for this renderer only (ADR 0049), like Unity's
MaterialPropertyBlock: the material asset and other renderers are unchanged. Names are a
shader graph's property names, or `color`, `emission`, `metalness`, `roughness` and
`texture` for the built-in lit and unlit materials. A texture is an asset path.

With `slot` (ADR 0371: an animation's `materials[slot].<name>` track), the override is for that material slot
only, whatever draws it (the model's own material included), and the built-in names also take the glTF
ones: `alphaCutoff`, `normalScale`, `occlusionStrength`, `clearcoatNormalScale`, `dispersion`,
`attenuationColor`, `attenuationDistance`, `iridescenceThicknessMinimum`, `iridescenceThicknessMaximum` and
`textureTransform.offset`, `.scale` and `.rotation`. A slot's colours are **linear** (as a model surface holds
them), not sRGB.

#### Parameters

##### name

`string`

##### value

[`MaterialPropertyValue`](API-Type-MaterialPropertyValue)

##### slot?

`number`

#### Returns

`void`

***

### setSharedMaterial()

```ts
setSharedMaterial(slot, m): void;
```

Defined in: [src/engine/render/components.ts:413](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L413)

Draw `m` in slot `slot`: a shared Material sets the slot's asset path; an instance is drawn as it is (renderers may share one). Null clears the slot.

#### Parameters

##### slot

`number`

##### m

[`Material`](API-Class-Material) \| `null`

#### Returns

`void`
