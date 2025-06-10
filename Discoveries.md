<br>
<p align="center">
<img src="https://raw.githubusercontent.com/kajupe/FFGear/main/images/ffgear_logo_small_centered.png" alt="FFGear Logo" height="60rem">
</p>

---

# Tile Textures
Tile Textures are a type of Array texture that come in two variants, norm(als) and orb. Different tiles are mapped over different parts of the material to add extra detail such as fabric texturing or chain-links or scales.\
There are 64 possible tile textures though not all are in use. The norm and orb variants always pair up, so if you have norm tile 3 you also have orb tile 3.

### Mapping
Tile Textures are affected by four values: Scale X, Scale Y, Rotation and Shear.\
**Scale X and Y** is, much like with the normal *Mapping* node in blender, inverse scale. So larger values mean the texture tiles more times resulting in smaller details.\
**Rotation** rotates them all together (shocking I know). This happens around the 0,1 UV coordinate.\
**Shear** shears them all together (also shocking). The base of this is where V is 1, so the top of the UV coordinates do not move.

I believe the order of these doesn't matter, but just in case it does I did `Shear > Rotation > Scaling`, which looks identical to in-game.

An important thing to note is that the values in the .mtrl file are not presented in this format, but are instead in a transformation matrix that you need to decompose. I stole all the math on how to do that from Penumbra, and I barely understand it, but it works. [Go look there](https://github.com/xivdev/Penumbra/blob/3d056623840592ffa8504577169270dac00bdad7/Penumbra/UI/AdvancedWindow/Materials/MtrlTab.CommonColorTable.cs#L500), or just steal [FFGear's function](https://github.com/kajupe/FFGear/blob/562ddfc307f51257995e52fd7e876ba4f4dcb323/FFGear/mtrl_handler.py#L87) if you want a python version.

**Shear** is by far the trickiest of these:
1. If your data is coming directly from the .mtrl file, you need to invert the shear values by -1 since the game does it backwards compared to Blender.
2. Convert degrees to radians by multiplying them by pi and dividing by 180. Or use the built in math operation.
3. Subtract the UV's V channel from 1, then multiply that by the tangent of the shear radians.
4. Add that to the UV's U channel, then use that as the new U and leave V as-is, use the original input.

### Channel Use
What the channels are used for

---

# Sphere Textures
Sphere Textures are round textures used to add cheap fake reflections, and other effects like iridescence. 

### Mapping
How to get their UVs

### Material Use
How they're used in the material
