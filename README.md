# Unity3D Resource Bundle Multi-Asset Exporter

Unity package to export `unity3d` asset bundles, for example for 7 Days to Die mods.
You define the assets, options and path of a bundle once, and update the file with a
single click. The classic export script of the modding community is included too.

## Installation

Add this Git URL using the Unity Package Manager:

https://github.com/OCB7D2D/UnityAssetExporter.git#upm@master

![Unity Package Manager](.images/unity-package-manager.png)

### Use a specific version

Use a release branch to install a specific version, for example:

https://github.com/OCB7D2D/UnityAssetExporter.git#upm@0.9.3

See the [available branches](https://github.com/OCB7D2D/UnityAssetExporter/branches).

### Add as a dependency to your Unity project

Add the Git URL using the Unity Package Manager, or add it to
`Packages/manifest.json`:

```json
{
  "dependencies": {
    "ch.ocbnet.unityassetexporter": "https://github.com/OCB7D2D/UnityAssetExporter.git#upm@master"
  }
}
```

## Quick start

1. Create an asset via **Assets > Create > Unity3D Bundle**.
2. Drop the prefabs, textures and other assets you want to export on **Objects**.
3. Click **Set unity3d resource path** and select a file in the `Resources` folder of
   your mod.
4. Click **Export unity3d resource**.

![Inspector with four assets to export](.images/unity-bundle-3d-assets.png)

## Documentation

- [Getting started](Docs/getting-started.md): create and export bundles, and use them
  in a mod
- [Options](Docs/options.md): folders, compression, logging and the classic menu
- [Platforms](Docs/platforms.md): graphics APIs, and what is needed to support Macs
- [Shader stripping](Docs/shader-stripping.md): leave out shader variants for smaller
  bundles and faster exports
- [Troubleshooting](Docs/troubleshooting.md): messages and common problems

## Changelog

### Version 0.9.3

- Remove the option to append a hash to the name, as it had no effect
- Show LZ4 as the default compression, as it is used for new bundles
- Fix missing OpenGL for Linux when exporting Mac and Linux only
- Split the documentation into several pages, and add more screenshots

### Version 0.9.2

- Export multiple selected bundles in one operation
- Stop batch exports when a bundle build fails
- Fix asset collection from included folders

### Version 0.9.1

- Optimize stripping for deferred vs shadow caster
- Some keywords (can) require opposite stripping

### Version 0.9.0

- Add more shader stripping option for passes
- Further Improve shader compile logging

### Version 0.8.1

- Switch package version for master to 9999.0.0

### Version 0.8.0

- Add more shader stripping option for passes

### Version 0.7.2

- Improve shader compile logging

### Version 0.7.1

- Add explicit shader stripping options  
  Can ensure fog variants to be present

### Version 0.7.0

- Add platform specific bundle options  
  To address MacOSX issues (e.g. shaders)
- Implement proper undo for unity editor
- Force shaders to build all graphics api
- Use our custom UPM packaging action

### Version 0.6.5

- Fix deployment issue and version
- Fix default filename for old script exporter

### Version 0.6.4

- Fix folder includes to not start from parent folder

### Version 0.6.3

- Fix issue when changing options without game loaded

### Version 0.6.2

- Add old exporter script with different compression options

### Version 0.6.0

- Initial version
