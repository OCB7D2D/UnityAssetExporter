# Getting started

This page explains how to export an asset bundle and use it in a mod for 7 Days to
Die. Use the same Unity version as the game for your project, or an older one of the
same release line. The game writes its Unity version at the top of its log file.

## Create a bundle

1. Create a folder for your bundles, for example `Bundles`.
2. Right-click in the folder, select **Create > Unity3D Bundle** and name the asset.

![Create a bundle asset](../.images/unity-bundle-3d-create.png)

3. Drop the assets you want to export on **Objects**. Dependencies are included
   automatically, so a prefab brings its materials, textures and shaders with it.
4. Click **Set unity3d resource path** and select where to store the bundle, usually in
   the `Resources` folder of your mod.
5. Click **Export unity3d resource**.

![Inspector with four assets to export](../.images/unity-bundle-3d-assets.png)

Click the export button again after you have changed any of the assets. The path is
stored relative to the `Assets` folder. If your Unity project is inside the folder of
your mod, you can move or copy both together.

You can also add whole folders, see [Options](options.md#folders).

## Export many bundles

Select several bundle assets in the Project window and click **Export all unity3d
bundles**. Search for `t:AssetBundleUnity3D` to find all of them. Each bundle uses its
own options and path:

![Inspector with three selected bundles](../.images/unity-bundle-3d-multiple.png)

The button is disabled until all selected bundles have a path. The export stops at the
first bundle that fails.

## Use the bundle in a mod

Refer to an asset with the path of the bundle, a question mark and the name of the
asset:

```xml
<property name="Model" value="#@modfolder:Resources/MyMod.unity3d?WoodCrate"/>
```

`@modfolder` is the folder of the mod that contains the XML file. Use
`@modfolder(OtherMod)` for a file of another mod, with the name from its `ModInfo.xml`.

The bundle also contains the full path of each asset in lowercase, for example
`assets/prefabs/woodcrate.prefab`. Upper and lower case don't matter. Give your assets
unique names: if there is a `ground.png` in two folders, the short name returns only
one of them.
