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

### 🔴 *Automatic Meddle Setup*
Marked in Red you'll see the button for quickly setting up characters exported using [Meddle](https://github.com/PassiveModding/Meddle). This is the recommended workflow since it just makes stuff easier, but FFGear is still fully functional even if your things are exported from something like TexTools.

Once clicked you will be prompted with a file browser window where you have to select your Meddle export's "cache" folder. This is usually placed next to your actual 3D model file. Once selecting that FFGear will search for all relevant .mtrl files and textures, and apply them to your selected objects, then look for dye information exported with Meddle and apply that, and finally create the actual material using that information. This process can take a couple seconds per material, and will be slower depending on how many objects you have selected.

If all goes well, this should be your "one-click" solution.

Holding CTRL when using this will cause it to only affect the selected objects. Other objects, even if using the same material, will be untouched.
&nbsp;  
&nbsp; 

### 🟢 *File Select Area*
Marked in Green is where you provide the material with the required files. Technically you can still create a material with none of these selected, it'll just be the blank template material and not of much use. You should ensure that the .mtrl file and all textures that material uses are selected before creating your material. You can select a file by clicking the folder icon to the right of the path-field to bring up the file browser.

To make this easier you have two buttons to assist you in selecting all the textures, FFGear can either grab the paths directly from a Meddle export, or by reading the .mtrl file for desired paths. To do this, press "Fetch Textures from MTRL" button and select a directory to search. If the textures you need are in there and named correctly (the names they have in the game files) then it will be automatically selected. When using this method or when selecting a file manually, FFGear will try to make the path relative if possible. This button is most helpful for non-Meddle exports.\
Of note: The Diffuse texture is almost always just used by really old gear from before A Realm Reborn. If your material doesn't have one, that's fine.

If you have multiple materials using the same textures, such as "\_a\_" and "\_b\_" variants, the "Copy to Other Materials" operator (small button on the right) will copy the selected paths to all such materials so you don't have to do it twice. Hold CTRL to have it only consider materials on the same object, or ALT to forcibly set the textures on all materials on the same object even if it's not a variant.
&nbsp;  
&nbsp; 

### 🔵 *Create / Reset Button*
Marked in Blue is the Create / Reset material button. Before a material has been created it will read "Create This Material", and it will then switch to "Reset This Material". It does what's on the tin, and sets up an FFGear material using the provided .mtrl file, textures, and the template material that ships with the addon.

Hold CTRL to have it only affect selected objects, leaving all others entirely untouched with their materials intact.\
Hold SHIFT to affect all materials across all selected objects.\
Hold ALT to perform a hard reset. By default FFGear tries to re-use node groups and textures if they're already in the Blender file, since that's generally desired and will reduce the number of duplicate data in your file. However if you don't want that, a hard reset will always grab the latest version of whatever is on disk without reusing anything. Expect duplicate data to be created, though.
v
Marked in Yellow is the dye area, which is the most fun to play around with! Here you can select your two dyes from the full list of 124, as of game-patch 7.2. If more get added it may take a little bit for FFGear to be updated and support the new options.

Below that are four buttons that become visible once your FFGear material has been created, with the main big one being **Update Color Ramps**. This will apply the dyes you have selected to your material. For the sake of optimization not all values in the color ramps are updated, only the ones the dye would actually change. If you hold ALT while pressing this then every value in all color ramps get re-calculated, similar to resetting the material.

However you probably won't have to click **Update Color Ramps** much since to the right of that is the **Auto Update Dyes** button. When toggled on (which it is by default), this will automatically update your material once you select a new dye. If you're on a really old system you might want to disable this to avoid major lag spikes when changing dyes.

To the right of THAT is the **Link Dyes** toggle, which I'll explain further down.

All the way on the left is the **Get Dyes from Meddle** button, which will set your dyes to whatever is stored in the Meddle export. Though if you have a Meddle export this would have already happened when using the **Automatic Meddle Setup**. It's useful if you want to reset your dyes to what they were before.
&nbsp;  
&nbsp; 

### 🟠 *Create / Reset Button*
Meow
&nbsp;  
&nbsp; 

### 🟣 *Create / Reset Button*
Meow
</div>

---

## Shader Guide
How to use the shader!