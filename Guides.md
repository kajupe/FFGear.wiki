<br>
<p align="center">
<img src="https://github.com/user-attachments/assets/cf0b83a3-83be-4aab-8217-a287e40a6d94" alt="FFGear Logo" height="60rem">
</p>

---

## Usage Guide
<div>
<img align="right" width="400rem" alt="A screenshot of the FFGear panel inside Blender, with sections marked in color" src="https://github.com/user-attachments/assets/eeeb428a-aaaf-4eb5-ada1-04829b4e6d54">
To the right you'll find a screenshot of what your FFGear panel could look like. Allow me to explain each section:
&nbsp;
&nbsp;

### *Automatic Meddle Setup*
Marked in Red you'll see the button for quickly setting up characters exported using [Meddle](https://github.com/PassiveModding/Meddle). This is the recommended workflow since it just makes stuff easier, but FFGear is still fully functional even if your things are exported from something like TexTools.

Once clicked you will be prompted with a file browser window where you have to select your Meddle export's "cache" folder. This is usually placed next to your actual 3D model file. Once selecting that FFGear will search for all relevant .mtrl files and textures, and apply them to your selected objects, then look for dye information exported with Meddle and apply that, and finally create the actual material using that information. This process can take a couple seconds per material, and will be slower depending on how many objects you have selected.

If all goes well, this should be your "one-click" solution.

Holding CTRL when using this will cause it to only affect the selected objects. Other objects, even if using the same material, will be untouched.
&nbsp;  
&nbsp; 

### *File Select Area*
Marked in Green is where you provide the material with the required files. Technically you can still create a material with none of these selected, it'll just be the blank template material and not of much use. You should ensure that the .mtrl file and all textures that material uses are selected before creating your material.

To make this easier you have two buttons to assist you in selecting all the
</div>

---

## Shader Guide
How to use the shader!