# Platforms

Most mods only need the default, which is **Standalone Windows**. Read this page if your
bundle contains materials or shaders, and you want to support Macs.

## Why shaders are different

Textures, models and sounds work on all platforms. Shaders are compiled for a graphics
API, and a bundle for Windows can't contain Metal, which Macs use:

| Bundle | OpenGL | Vulkan | D3D11 | Metal |
| --- | --- | --- | --- | --- |
| Windows | yes | yes | yes | no |
| Linux | yes | yes | no | no |
| Mac OSX | yes | no | no | yes |

The Windows bundle therefore works on Linux too, and on Macs only with OpenGL. This also
affects bundles without your own shaders, as each material brings its shader with it.

## Export for Macs

Enable **Standalone Mac OSX** under **Target Platforms**:

![Options for platforms and graphics APIs](../.images/unity-bundle-3d-platforms.png)

The export then writes two files:

| File | Content |
| --- | --- |
| `MyMod.unity3d` | OpenGL, Vulkan and D3D11 |
| `MyMod.metal.unity3d` | Metal |

The game doesn't select the second file by itself. There are two ways to use it:

- Offer a separate download for Macs, where the Metal file replaces the normal one under
  its name.
- Load the file by code if your mod has a DLL:

```csharp
bool isMetal = SystemInfo.graphicsDeviceType == GraphicsDeviceType.Metal;
string bundle = isMetal ? "MyMod.metal.unity3d" : "MyMod.unity3d";
string path = "#@modfolder(MyMod):Resources/" + bundle + "?MyShader";
Shader shader = DataLoader.LoadAsset<Shader>(path);
```

## Options

| Option | Effect |
| --- | --- |
| Strip redundant APIs | Leaves out APIs that are in the Windows bundle already. The Mac bundle then only contains Metal, and a bundle for Linux isn't needed. Leave it enabled. |
| Separate Shaders Only | The bundles for Mac and Linux only contain the shaders that are listed directly in **Objects**. |
| Graphics API support | Disable an API to leave it out of all bundles. Users who start the game with it will not see your materials correctly. |

**Separate Shaders Only** keeps the Metal file small, but is only useful if your code
loads the shaders and assigns them to the materials. Shaders that are only used by a
material in the list are not found, and the export fails if there is no shader in the
list at all.

If you disable **Strip redundant APIs**, each bundle contains all APIs of its platform.
The files are then named `MyMod.mac.unity3d` and `MyMod.nix.unity3d`.
