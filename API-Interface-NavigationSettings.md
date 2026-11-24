# Interface: NavigationSettings

Defined in: [src/engine/nav/settings.ts:191](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/nav/settings.ts#L191)

The `navigation` project settings section.

## Properties

### agentTypes

```ts
agentTypes: NavAgentType[];
```

Defined in: [src/engine/nav/settings.ts:192](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/nav/settings.ts#L192)

***

### areas

```ts
areas: NavArea[];
```

Defined in: [src/engine/nav/settings.ts:193](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/nav/settings.ts#L193)

***

### avoidanceLayers

```ts
avoidanceLayers: string[];
```

Defined in: [src/engine/nav/settings.ts:219](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/nav/settings.ts#L219)

Names of the avoidance layers (Foxfire's `NavAvoidanceLayerNames`): index = bit, up to 32; "" = unnamed (it
still works, shown as "Layer n"). Editor labels only: agent types and obstacles store bits.

***

### build

```ts
build: NavBuildSettings;
```

Defined in: [src/engine/nav/settings.ts:204](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/nav/settings.ts#L204)

***

### cellHeight

```ts
cellHeight: number;
```

Defined in: [src/engine/nav/settings.ts:201](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/nav/settings.ts#L201)

***

### cellSize

```ts
cellSize: number;
```

Defined in: [src/engine/nav/settings.ts:200](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/nav/settings.ts#L200)

Fixed voxels: width and height.

***

### cellsPerRadius

```ts
cellsPerRadius: number;
```

Defined in: [src/engine/nav/settings.ts:198](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/nav/settings.ts#L198)

Auto voxels: cells across an agent's radius.

***

### chunkGrid

```ts
chunkGrid: number;
```

Defined in: [src/engine/nav/settings.ts:213](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/nav/settings.ts#L213)

Chunk bounds snap to this world grid (x and z); 0 = none.

***

### flightAutoRefine

```ts
flightAutoRefine: NavFlightAutoRefine;
```

Defined in: [src/engine/nav/settings.ts:210](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/nav/settings.ts#L210)

***

### flightAutoRefineMaxCells

```ts
flightAutoRefineMaxCells: number;
```

Defined in: [src/engine/nav/settings.ts:211](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/nav/settings.ts#L211)

***

### flightCellSize

```ts
flightCellSize: number;
```

Defined in: [src/engine/nav/settings.ts:207](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/nav/settings.ts#L207)

***

### flightCellsPerRadius

```ts
flightCellsPerRadius: number;
```

Defined in: [src/engine/nav/settings.ts:206](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/nav/settings.ts#L206)

***

### flightHeadroomRadii

```ts
flightHeadroomRadii: number;
```

Defined in: [src/engine/nav/settings.ts:208](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/nav/settings.ts#L208)

***

### flightOpenToSkyOnly

```ts
flightOpenToSkyOnly: boolean;
```

Defined in: [src/engine/nav/settings.ts:209](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/nav/settings.ts#L209)

***

### flightVoxels

```ts
flightVoxels: NavVoxelSizing;
```

Defined in: [src/engine/nav/settings.ts:205](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/nav/settings.ts#L205)

***

### orientation

```ts
orientation: NavOrientationSettings;
```

Defined in: [src/engine/nav/settings.ts:194](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/nav/settings.ts#L194)

***

### runtime

```ts
runtime: NavRuntimeSettings;
```

Defined in: [src/engine/nav/settings.ts:214](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/nav/settings.ts#L214)

***

### surfaceRings

```ts
surfaceRings: NavSurfaceRing[];
```

Defined in: [src/engine/nav/settings.ts:195](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/nav/settings.ts#L195)

***

### tileSize

```ts
tileSize: number;
```

Defined in: [src/engine/nav/settings.ts:203](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/nav/settings.ts#L203)

Columns per tile side (16-256).

***

### voxels

```ts
voxels: NavVoxelSizing;
```

Defined in: [src/engine/nav/settings.ts:196](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/nav/settings.ts#L196)
