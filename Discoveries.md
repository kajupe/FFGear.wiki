<br>
<p align="center">
<img src="https://raw.githubusercontent.com/kajupe/FFGear/main/images/ffgear_logo_small_centered.png" alt="FFGear Logo" height="60rem">
</p>

---

# Tile Textures
Tile Textures are a type of Array texture that come in two variants, norm(als) and orb. Different tiles are mapped over different parts of the material to add extra detail such as fabric texturing or chain-links or scales.\
There are 64 possible tile textures though not all are in use. The norm and orb variants always pair up, so if you have norm tile 3 you also have orb tile 3.

### Mapping
Tile Textures are affected by four values: Scale U, Scale V, Rotation and Shear.\
**Scale U and V** is, much like with the normal *Mapping* node in blender, inverse scale. So larger values mean the texture tiles more times resulting in smaller details.\
**Rotation** rotates them all together (shocking I know). This happens around the 0,1 UV coordinate.\
**Shear** shears them all together (also shocking). The base of this is where V is 1, so the top of the UV coordinates do not move.

I believe the order of these doesn't matter, but just in case it does I did `Shear > Rotation > Scaling`, which looks identical to in-game.

An important thing to note is that the values in the .mtrl file are not presented in this format, but are instead in a transformation matrix that you need to decompose. I stole all the math on how to do that from Penumbra, and I barely understand it, but it works. [Go look there](https://github.com/xivdev/Penumbra/blob/3d056623840592ffa8504577169270dac00bdad7/Penumbra/UI/AdvancedWindow/Materials/MtrlTab.CommonColorTable.cs#L500), or just steal [FFGear's function](https://github.com/kajupe/FFGear/blob/562ddfc307f51257995e52fd7e876ba4f4dcb323/FFGear/mtrl_handler.py#L87) if you want a python version.

**Shear** is by far the trickiest of these:
1. If your data is coming directly from the .mtrl file, you need to invert the shear values by -1 since the game does it backwards compared to Blender.
2. Convert degrees to radians by multiplying them by pi and dividing by 180. Or use the built in math operation.
3. Subtract the UV's V channel from 1, then multiply that by the tangent of the shear radians.
4. Add that to the UV's U channel, then use that as the new U and leave V as-is, use the original input.
![Tile_Shear_Nodes](https://github.com/user-attachments/assets/bf70304a-1cee-4141-bf7f-618591d11a03)

**Rotation** isn't as bad:
1. Convert the rotation degrees to radians and invert them by multiplying by -1.
2. Use that as the Angle in a Vector Rotate node. Its type should be Axis Angle and the Center should be set to (0,1,0) with the Axis at (0,0,1). 
3. Since its possible to get negative values (which we don't want) Add 2 then Modulo 1, for safety.
![Tile_Rotate_Nodes](https://github.com/user-attachments/assets/6123b0ce-3ef9-415e-976d-fc29b5a1cb44)

You'll notice that at the start of both of these I subtract 1000. This is because since I'm getting the rotation and sheer values (which can be negative) through color ramps (which can't be negative) I add 1000 in the code before putting it in Blender, knowing I can later subtract 1000 in the material to get my negative values back.

**Scale** is very straightforward:
1. Scale the vectors using a Mapping node, the scale values are the Scale U and V values as X and Y with no adjustments needed.
2. Add some large number to avoid negative values, I used 18000.
3. Modulo by 1
![Tile_Scale_Nodes](https://github.com/user-attachments/assets/ed3ad2a4-d813-4178-ac1e-b80c1d1aa3d4)

Doing this will give you correctly positioned UV "squares" with regular 0-1 coordinates. I have all the Tile Textures in a one-texture grid, and map those 0-1 coordinates to a smaller slice of that texture depending on which tile I want.\
You can look at the node groups yourself to gain a better understanding if needed!
&nbsp;  
&nbsp;  

### Channel Use
What the channels are used for

---

# Sphere Textures
Sphere Textures are round textures used to add cheap fake reflections, and other effects like iridescence. 

### Mapping
How to get their UVs

### Material Use
How they're used in the material
