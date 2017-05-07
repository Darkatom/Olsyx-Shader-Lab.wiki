Welcome to my shader lab! This is the home page. Here you will find the index to each shader documentation and a little scope of what I am planning next. Each shader page is fully documented with the sources I learnt from, algorithms and images showing the full potential of each shader.

Every shader here is protected under the [LGPL-3.0 license](https://tldrlegal.com/license/gnu-lesser-general-public-license-v3-(lgpl-3)#summary), which states that everything is provided as-is, you can use them **freely** in any of your projects, both free and commercial ones, as long as you credit me as the author for them.

## Index
### Shaders
* [Standard](/Darkatom/Olsyx-Shader-Lab/wiki/(Shader)-Standard)
* [Toon Shader](/Darkatom/Olsyx-Shader-Lab/wiki/(Shader)-Toon-Shader)
* [Glitch](/Darkatom/Olsyx-Shader-Lab/wiki/(Shader)-Glitch)
* [Single Lights](/Darkatom/Olsyx-Shader-Lab/wiki/(Shader)-Single-Lights)
* Variations
  * [Crazy Parrot](/Darkatom/Olsyx-Shader-Lab/wiki/(Shader)-Crazy-Parrot)
  * [Standard Transition](/Darkatom/Olsyx-Shader-Lab/wiki/(Shader)-Standard-Transition)

### Shader Libraries
* [Olsyx Lighting](/Darkatom/Olsyx-Shader-Lab/wiki/(Library)-Olsyx-Lighting)
* [Olsyx Shadows](/Darkatom/Olsyx-Shader-Lab/wiki/(Library)-Olsyx-Shadows)
* [Olsyx Toon](/Darkatom/Olsyx-Shader-Lab/wiki/(Library)-Olsyx-Toon)
* [Olsyx Transition](/Darkatom/Olsyx-Shader-Lab/wiki/(Library)-Olsyx-Transition)
* [Olsyx Glitch](/Darkatom/Olsyx-Shader-Lab/wiki/(Library)-Olsyx-Glitch)

### Scripts
* [Scorch](/Darkatom/Olsyx-Shader-Lab/wiki/(Script)-Scorch)

## Road-map
* Rim light. The Toon Shader does have something similar —the unlit property—, but I want actual rim light.
  * It would be implemented as an extra feature for every non-variation shader.
* Glass shader, with fresnel, glossiness...
  * It would be implemented as an extra feature for every non-variation shader.
  * It would also be implemented for the Standard Transition.
* Crystal reflectance shader. [This image](https://68.media.tumblr.com/bee5538e585f7b363c11906afc2ea698/tumblr_olj47lNf8T1w2q0apo1_400.gif) is my reference.
* A better outliner shader.
  * That outlines cutout, fade and transparent textures, which Toon Shader currently doesn't.
  * Add it to the toon shader as a user-choice.
* Ghost shader. The kind you can see through walls.
* Toon Standard Transition shader. 