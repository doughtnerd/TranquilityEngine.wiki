# Class: MeshRenderer

Defined in: [src/engine/render/meshRenderer.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L22)

Draws a mesh with a material (ADR 0043, 0044). `mesh` is a model asset (`asset:models/robot.fbx`
draws all its meshes, `asset:models/robot.fbx#Body` one of them) or a built-in mesh
(`builtin:cube`, `sphere`, `capsule`, `cylinder`, `plane`, `quad`). Meshes are lit by the
World's Lights; a World with no Light gets a default sun and ambient light.

## Extends

- [`Component`](API-Class-Component)

## Implements

- `LodMember`
- `FieldWriteObserver`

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

### lightmapScale

```ts
lightmapScale: number = 1;
```

Defined in: [src/engine/render/meshRenderer.ts:80](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L80)

ADR 0690 §1: how many lightmap texels it gets, relative to the scene's texels per unit (1).

***

### receiveGI

```ts
receiveGI: "lightmaps" | "lightProbes" = "lightmaps";
```

Defined in: [src/engine/render/meshRenderer.ts:88](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L88)

ADR 0690 as amended (2026-12-19; Unity's "Receive Global Illumination"): where a renderer that contributes GI gets
its own baked light. `lightmaps`: texels of its own. `lightProbes`: none; it still shadows and bounces light in the
bake, and is lit by the light probes, as a moving renderer is (for large or far things whose texels would cost
more than they show: cliffs, distant rocks).

## Accessors

### castShadows

Defined in: [src/engine/render/meshRenderer.ts:45](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L45)

Cast shadows from Lights with `castShadows` on.

#### Implementation of

`LodMember.castShadows`

***

### contributeGI

Defined in: [src/engine/render/meshRenderer.ts:77](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L77)

ADR 0690 §1: bake this renderer into the scene's lightmaps. It must not move at runtime: a lightmapped renderer
whose node moves warns once and falls back to the light probes.

***

### distanceField

Defined in: [src/engine/render/meshRenderer.ts:102](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L102)

ADR 0784 §1 (Unreal's "Affect Distance Field Lighting"): whether its mesh is in the global distance field that dynamic
global illumination, traced reflections and many lights' shadow rays trace. Off: light passes through it there.
Its model's import setting builds the field; detail meshes are left out by rule.

***

### enabled

#### Get Signature

```ts
get enabled(): boolean;
```

Defined in: [src/engine/core/Component.ts:63](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L63)

##### Returns

`boolean`

#### Set Signature

```ts
set enabled(value): void;
```

Defined in: [src/engine/core/Component.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L67)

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

Defined in: [src/engine/core/Component.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L43)

Unity-style alias for `node`.

##### Returns

[`GameObject`](API-Class-GameObject)

#### Implementation of

`LodMember.gameObject`

#### Inherited from

[`Component`](API-Class-Component).[`gameObject`](API-Class-Component#gameobject)

***

### isActiveAndEnabled

#### Get Signature

```ts
get isActiveAndEnabled(): boolean;
```

Defined in: [src/engine/core/Component.ts:74](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L74)

True when enabled, the node is active in the hierarchy, and the node is in a loaded world.

##### Returns

`boolean`

#### Implementation of

`LodMember.isActiveAndEnabled`

#### Inherited from

[`Component`](API-Class-Component).[`isActiveAndEnabled`](API-Class-Component#isactiveandenabled)

***

### material

Defined in: [src/engine/render/meshRenderer.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L36)

A material asset (`asset:materials/wood.material.json`). Empty: the model's own materials,
or the default material (white, lit) for meshes without one.

***

### materialInstance

#### Get Signature

```ts
get materialInstance(): Material;
```

Defined in: [src/engine/render/meshRenderer.ts:191](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L191)

Slot 0's own Material (Unity's `renderer.material`; `getMaterialInstance(0)`).

##### Returns

[`Material`](API-Class-Material)

***

### materials

Defined in: [src/engine/render/meshRenderer.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L43)

A material asset per material slot (ADR 0089), drawn in place of `material` for that slot.
The slots are the model's own materials, in the order its meshes first use them (a built-in
mesh has one); an empty entry, or none, leaves the slot to `material`, then to the model's
import settings, then to the model's own material.

***

### mesh

Defined in: [src/engine/render/meshRenderer.ts:31](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L31)

***

### node

#### Get Signature

```ts
get node(): GameObject;
```

Defined in: [src/engine/core/Component.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L38)

The node this component is on.

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`Component`](API-Class-Component).[`node`](API-Class-Component#node)

***

### occlusion

Defined in: [src/engine/render/meshRenderer.ts:71](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L71)

Its part in occlusion culling (ADR 0543 §3). Auto: hides what's behind it when it has occluder geometry, an opaque
material and is wide enough on screen, and is hidden when something covers it. Occluder: hides what's behind it
whatever its width. Occludee: never hides anything, is hidden when covered. None: never hides anything and is always
drawn. Scripts may change it every frame (a door that occludes when closed).

#### Implementation of

`LodMember.occlusion`

***

### owner

#### Get Signature

```ts
get owner(): GameObject;
```

Defined in: [src/engine/core/Component.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L51)

The node this component acts for: the node itself when attached directly, or the parent
node when this component lives on a component node (ADR 0009).

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`Component`](API-Class-Component).[`owner`](API-Class-Component#owner)

***

### receiveDecals

Defined in: [src/engine/render/meshRenderer.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L54)

ADR 0785 §6.7 (0395's open per-mesh opt-out): whether decals change this mesh's surface (its colour, normal and
material values, before lighting). Turn it off for characters, held props and vehicles that decals shouldn't mark.
Saved and shown; the decal pass that reads it is a later wave.

***

### receiveShadows

Defined in: [src/engine/render/meshRenderer.ts:47](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L47)

Show shadows cast onto it.

***

### sharedMaterial

#### Get Signature

```ts
get sharedMaterial(): Material | null;
```

Defined in: [src/engine/render/meshRenderer.ts:182](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L182)

The Material slot 0 draws (`getSharedMaterial(0)`); assigning sets slot 0 (`setSharedMaterial(0, m)`). A renderer without material slots has only slot 0, drawn by every mesh.

##### Returns

[`Material`](API-Class-Material) \| `null`

#### Set Signature

```ts
set sharedMaterial(m): void;
```

Defined in: [src/engine/render/meshRenderer.ts:186](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L186)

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

Defined in: [src/engine/render/meshRenderer.ts:200](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L200)

Every slot's Material (Unity's `sharedMaterials`): slot 0, then the slots `materials` lists or
Materials were assigned to. The model decides how many slots it has (ADR 0089); a slot past the
list draws `material`.

##### Returns

([`Material`](API-Class-Material) \| `null`)[]

#### Set Signature

```ts
set sharedMaterials(ms): void;
```

Defined in: [src/engine/render/meshRenderer.ts:205](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L205)

##### Parameters

###### ms

readonly ([`Material`](API-Class-Material) \| `null`)[]

##### Returns

`void`

***

### sortingOffset

Defined in: [src/engine/render/meshRenderer.ts:95](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L95)

ADR 0779 §5 (Godot's `sorting_offset`): metres taken off its distance to the camera when transparent draws sort back
to front. Positive draws it as if nearer (over the transparents just in front of it), negative as if farther. Opaque
draws ignore it.

***

### time

#### Get Signature

```ts
get time(): Readonly<TimeState>;
```

Defined in: [src/engine/core/Component.ts:99](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L99)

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

Defined in: [src/engine/core/Component.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L57)

The Transform of the node this component is on, if it has one.

##### Returns

[`Transform`](API-Class-Transform)

#### Inherited from

[`Component`](API-Class-Component).[`transform`](API-Class-Component#transform)

***

### variant

Defined in: [src/engine/render/meshRenderer.ts:60](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L60)

The model's material variant to draw (glTF `KHR_materials_variants`, ADR 0118), by name; empty
draws the file's default materials. It changes only slots drawing the model's own material: a
slot with a material asset keeps it. The choices are `variants`.

***

### variants

#### Get Signature

```ts
get variants(): readonly string[];
```

Defined in: [src/engine/render/meshRenderer.ts:115](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L115)

The names of the material variants the model offers (ADR 0118): empty until it has loaded, or for a model without variants.

##### Returns

readonly `string`[]

***

### world

#### Get Signature

```ts
get world(): WorldHandle;
```

Defined in: [src/engine/core/Component.ts:88](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L88)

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

Defined in: [src/engine/render/meshRenderer.ts:295](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L295)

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

Defined in: [src/engine/render/meshRenderer.ts:280](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L280)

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

Defined in: [src/engine/render/meshRenderer.ts:171](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L171)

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

Defined in: [src/engine/render/meshRenderer.ts:275](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L275)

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

Defined in: [src/engine/render/meshRenderer.ts:151](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L151)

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

Defined in: [src/engine/core/Component.ts:109](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L109)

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

Defined in: [src/engine/render/meshRenderer.ts:259](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L259)

Override one of the material's properties for this renderer only (ADR 0049), like Unity's
MaterialPropertyBlock: the material asset and other renderers are unchanged. Names are a
shader graph's property names, or `color`, `emission`, `metalness`, `roughness` and
`texture` for the built-in lit and unlit materials (lit and physical also take `heightScale` and `parallax`, ADR
0691). A texture is an asset path.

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

Defined in: [src/engine/render/meshRenderer.ts:159](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L159)

Draw `m` in slot `slot`: a shared Material sets the slot's asset path; an instance is drawn as it is (renderers may share one). Null clears the slot.

#### Parameters

##### slot

`number`

##### m

[`Material`](API-Class-Material) \| `null`

#### Returns

`void`
