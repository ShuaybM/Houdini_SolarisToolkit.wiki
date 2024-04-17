## How it works:
-The plugin will prompt you to select a directory. 

-Once you select it, it will check to find material library nodes, and if multiple are found, it will prompt you to select between them. 

-Once selected, it will ask you for a filter, in case you have multiple of the same texture in the same folder (such as lod_textures). You can either input a string which will filter by those or leave it blank if the folder contains the textures you need.

-It will then proceed to make a subnet with the name of the folder you gave it, check for Albedo, Roughness, Subsurface, Opacity, Normal and Displacement maps and add mtlx image nodes for all the ones found, with the correct connections needed to make them work well in Houdini 

Note: it checks for certain file types and variations of texture names. I will list all the variations below

## Known issues:
If you have multiple of the same texture type in the folder selected, it will create image nodes for each one, as it does not know how to pick between them. For now, please make sure to add a filter if your folder needs it while I address this issue.


## Variations
Image Types: png, jpg, jpeg

Albedo Types: albedo, Albedo, diffuse, Diffuse

Roughness Types: roughness, Roughness

Subsurface Types: subsurface, Subsurface, translucency, Translucency

Opacity Types: opacity, Opacity

Normal Types: normal, Normal

Displacement Types: displacement, Displacement, height, Height



## Usage:

Example Scene

![karma_initial](https://github.com/ShuaybM/Houdini_SolarisToolkit/assets/41960930/b2fbb4e2-f44c-47bc-bf20-c7f8b9c33863)


Run the tool

![Run_Tool](https://github.com/ShuaybM/Houdini_SolarisToolkit/assets/41960930/f841b1d6-bad6-4cd4-8d9a-2c9c565dca1a)

Select Directory

![karma_select_directory](https://github.com/ShuaybM/Houdini_SolarisToolkit/assets/41960930/60e2144c-f83c-41b6-818c-d98956f5ee55)

If there are multiple material library nodes, select one

![pick_material_library](https://github.com/ShuaybM/Houdini_SolarisToolkit/assets/41960930/800bce8a-39c2-4f0a-abf5-e6c376e8619e)

Add a filter if needed, to only select textures with a certain string in them

![karma_add_filter_if_needed](https://github.com/ShuaybM/Houdini_SolarisToolkit/assets/41960930/5671fcfa-ccc5-44d9-943b-a05953231182)

Example of where you need a filter

![filter_textures](https://github.com/ShuaybM/Houdini_SolarisToolkit/assets/41960930/3b4d716a-bd4b-4937-9159-ee715d2704d7)

Example of where you don't need a texture

![non_filter_textures](https://github.com/ShuaybM/Houdini_SolarisToolkit/assets/41960930/5ce3213e-188c-47b2-a035-96089b3c1ecb)

Enjoy a Karma ready material automatically set up

![material_made](https://github.com/ShuaybM/Houdini_SolarisToolkit/assets/41960930/adf85a35-8a6c-4d2b-9946-b41d90842c7d)

Can be used straight away (will be auto linked soon!)

![karma_final](https://github.com/ShuaybM/Houdini_SolarisToolkit/assets/41960930/600e1459-c45b-4377-9cdd-e464295f145d)


