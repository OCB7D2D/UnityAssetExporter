# Shader stripping

Unity compiles many variants of each shader, for example with and without fog, shadows
or instancing. Variants that the game never uses only make the bundle larger and the
export slower. The options under **Shader Stripping** leave them out:

![Options to strip shader variants](../.images/unity-bundle-3d-stripping.png)

The defaults are meant for 7 Days to Die. Only change them if you know what your
materials need, and check the result in the game. If a needed variant is missing, objects
can be invisible or have a wrong color, light or shadow.

As an example, a prefab with the Standard shader compiled 384 variants with the defaults
and had 254 KB. With the forward passes, the meta pass, instancing and exponential fog
stripped too, these were 20 variants and 35 KB.

## Fog

Each option strips the variants for one type of fog. **Linear** and **ExpSquared** are
stripped by default. Don't strip **None** and **Exponential** without a test, as
materials may be drawn without fog or not at all.

## Passes

A pass is one step of drawing an object:

| Option | Used for | When to strip |
| --- | --- | --- |
| Meta | Baked light in the Unity editor | Always safe for mods |
| Deferred | Opaque and cutout materials | Usually never |
| Forward Base | Transparent materials, main light | If all materials are opaque or cutout |
| Forward Add | Transparent materials, other lights | If all materials are opaque or cutout |
| Shadow Caster | Shadows cast by the object | If it should not cast any shadows |

## Instancing

Instancing draws many copies of the same mesh at once. Strip **Instancing** if none of
your materials use it, or **Non-Instancing** if all of them always do. Never strip both.

## Lightmaps

Baked and realtime lightmaps are made for fixed Unity scenes. All six options are
enabled by default.

## Light Probe and HDR

These two keywords are needed in one pass, but not in the other. The two **Deferred vs
Shadow** options are enabled by default and strip them the right way:

| Pass | Kept variants |
| --- | --- |
| Deferred | With light probes, with HDR on |
| Shadow Caster | Without light probes, with HDR off |

The **On** and **Off** options below strip the variants in all passes. They are only
available if you disable the **Deferred vs Shadow** option above them.

## Check the result

Enable **Enable Detailed Logging** and export the bundle. The console then shows for each
shader and pass how many variants were stripped and compiled:

```
Standard: Deferred Vertex variants stripped: 18, compiling: 6
```

Nothing is stripped by these options if **Development Build** is enabled in the build
settings of Unity.
