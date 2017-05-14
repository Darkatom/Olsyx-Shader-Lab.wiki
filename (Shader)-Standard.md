![Standard Shader](https://github.com/Darkatom/Olsyx-Shader-Lab/blob/master/Screenshots/Standard.PNG?raw=true)

For a detailed explanation on the code, check [CatlikeCoding Rendering Tutorials](http://catlikecoding.com/unity/tutorials/).

A standard realistic shading for objects. It was made thanks to CatlikeCoding's render tutorials. 

## Features
* Indirect Light + Direct Light 
* Normals
* Forward pass
* Deferred pass
* Shadows on the object
* Shadow casting
* It **DOES NOT** work with baked lights

## GUI
![Standard Shader GUI](https://github.com/Darkatom/Olsyx-Shader-Lab/blob/master/Screenshots/GUIs/Standard_GUI.PNG?raw=true)

### Main maps
* Albedo + Tint, with Render Options: Opaque, Fade, Cutout and Transparent
* Metallic, with options: Uniform, Smoothnes, Metallic Alpha
* Normals
* Emission
* Occlusion

### Secondary maps - Details
* Mask
* Albedo
* Normals

## How to use
You will need to import the following files into your Unity project:
* `Olsyx_Standard.shader` - This is the shader itself
* `OlsyxLighting.cginc` - Lighting library
* `OlsyxShadows.cginc` - Shadow casting library
* `OlsyxShaderGUI.cs` - Base script for all my custom shader inspector GUIs
* `OlsyxStandardShaderGUI.cs` - This shader's custom GUI

## Performance
Great performance.

* * *
## Sources:
 * [CatlikeCoding's Render Tutorials](catlikecoding.com/unity/tutorials/)