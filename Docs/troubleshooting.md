# Troubleshooting

## Export

| Problem | Solution |
| --- | --- |
| There is no button to export | Click **Set unity3d resource path** first. |
| **Export all unity3d bundles** is disabled | One of the selected bundles has no path yet. |
| `Failed to export bundle ...` | Look at the errors above it in the console. It also happens if **Objects** is empty, or if **Separate Shaders Only** is enabled without a shader in the list. |
| The bundle is very small and has no assets | Enable **Include assets from folders** if you have added folders. |
| Assets of sub-folders are missing | Enable **Search folders recursively**. |
| The export takes very long | Look at the number of compiled shader variants, and see [Shader stripping](shader-stripping.md). Later exports are faster, as Unity keeps compiled shaders. |
| The bundle is larger than expected | Dependencies are included too. Check the size and compression of the textures used by your materials. |

## In the game

| Problem | Solution |
| --- | --- |
| An asset is not found | Check the path and the name after the question mark, and that the asset or its folder is in **Objects**. |
| The bundle doesn't load | Check that it was exported with a Unity version that matches the game. |
| Changes are not visible | Export the bundle again, and restart the game. |
| A wrong texture or model is shown | Two assets have the same name. Rename one, or use the full path. |
| Materials are wrong only on Macs | The bundle has no shaders for Metal, see [Platforms](platforms.md). |
| Materials are wrong everywhere | Reset your changes to the **Shader Stripping** options. |
