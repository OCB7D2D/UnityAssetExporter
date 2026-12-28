# Options

Changes to the options can be undone. See [Platforms](platforms.md) and [Shader
stripping](shader-stripping.md) for the options in these two sections.

## Folders

Enable **Include assets from folders** to add folders to **Objects**. The export then
includes all assets that are in these folders at that time, so you don't have to update
the list for new files:

![Inspector with two folders](../.images/unity-bundle-3d-folders.png)

| Option | Effect |
| --- | --- |
| Include assets from folders | Adds the assets directly inside the listed folders. |
| Search folders recursively | Also adds the assets of all sub-folders. |

You can mix folders and single assets. Without the first option, folders in the list are
ignored, and the bundle is empty if there is nothing else.

## Logging

| Option | Effect |
| --- | --- |
| Enable Detailed Logging | Logs the assets found in folders, the graphics APIs, and how many variants of each shader are compiled and stripped. |
| Enable Verbose Logging | Logs each compiled shader variant. Only use it to look for a certain variant, as there can be thousands. |

The number of compiled and skipped shader variants is always logged.

## Bundle Compression

| Option | File size | Loading |
| --- | --- | --- |
| LZMA | Smallest | Slow, as everything must be unpacked first |
| LZ4 | Small | Fast |
| None | Largest | Fastest |

Use **LZ4** for mods, which is the default for new bundles. A download is compressed anyway,
so LZMA saves little there. For a test bundle with one texture, the files had 393 KB
(LZMA), 535 KB (LZ4) and 704 KB (None).

## Deterministic bundles

| Option | Effect |
| --- | --- |
| Create Deterministic Asset Bundle | Uses stable IDs for the assets in the bundle. Current Unity versions always do this. |

## Path

**Set unity3d resource path** opens a dialog to select the file. You can also edit the
text below, which is relative to the `Assets` folder of the project. **Open path in
explorer** is shown when the file exists.

## Classic menu

The classic script exports the current selection, without creating an asset for the
bundle. Select your assets or folders in the Project window, and use one of these
entries of the **Assets** menu or the right-click menu:

![Menu entries of the classic script](../.images/unity-exporter-script-options.png)

You must select the assets and the path each time. The bundle is made for Windows with
D3D11, OpenGL and Vulkan. The options of this guide are not used, and no shader variants
are stripped by them.
