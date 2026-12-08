# Type Alias: ProjectSettingsInput

```ts
type ProjectSettingsInput = { [K in Exclude<keyof ProjectSettings, keyof ProjectSettingsInputForms>]?: ProjectSettings[K] extends object[] | string[] ? ProjectSettings[K] : ProjectSettings[K] extends object ? Partial<ProjectSettings[K]> : ProjectSettings[K] } & { [K in keyof ProjectSettingsInputForms]?: ProjectSettingsInputForms[K] };
```

Defined in: [src/engine/core/settings.ts:150](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/settings.ts#L150)
