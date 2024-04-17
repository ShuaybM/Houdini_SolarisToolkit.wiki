## How it works:
The plugin will prompt you with a text box where you can input a string. This should match whatever naming convention you are using for the end of a piece of geometry you have in the scene. This is typically a null node that has been named RENDER_x or OUT_x. 
It generates the node tree to be filled with a typical scene assembly, and import any nodes matching the string you gave it as SOP Imports, setting the stage path to 'geometry' followed by the node name. 
And there you have it! A complete Solaris scene which is free to be modified however you want

## Known issues:
The light mixer is not prelinked to the lights. This is being looked into 





## Usage:

Scene Objects

![render_box](https://github.com/ShuaybM/Houdini_SolarisToolkit/assets/41960930/e0cfc572-94df-4431-9f8a-3eb40abce099)
![render_sphere](https://github.com/ShuaybM/Houdini_SolarisToolkit/assets/41960930/b6e866e7-c0bf-49eb-bbc0-6b12f04bb56f)
![render_torus](https://github.com/ShuaybM/Houdini_SolarisToolkit/assets/41960930/7d017249-709e-4342-ba99-ca87bd40c204)
![render_platonic](https://github.com/ShuaybM/Houdini_SolarisToolkit/assets/41960930/a3302e20-a6d6-403a-abc2-a846797bbc48)

Run the tool

![Run_Tool](https://github.com/ShuaybM/Houdini_SolarisToolkit/assets/41960930/f841b1d6-bad6-4cd4-8d9a-2c9c565dca1a)

Input text used to refer to each piece of geometry

![Setup-Enter_text](https://github.com/ShuaybM/Houdini_SolarisToolkit/assets/41960930/3c10ad7a-f78d-4f51-a7f2-78bbca597acd)

Have a finished scene

![Setup_complete](https://github.com/ShuaybM/Houdini_SolarisToolkit/assets/41960930/34800bc2-95e3-4da1-ae64-1cbf519f2eef)
