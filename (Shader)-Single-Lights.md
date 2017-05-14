### Introduction
A series of shaders that only manage one type of light. These would be _Ambient_, _Diffuse_ and _Specular_ light contributions. These are the baby steps to learning how to shader.

You may use the _Olsyx Tool Bag_ functions to achieve these effects.

## Code
### Ambient Light
Vertex:
```HLSL
float4 vertexShader(float4 v:POSITION) : SV_POSITION{
    return mul(UNITY_MATRIX_MVP, v);
}
```
Fragment:
```HLSL
fixed4 fragmentShader() : SV_Target{
    return _AmbientLightColor * _AmbientLightIntensity;
}
```

### Diffuse Light
Vertex:
```HLSL
   output.position = mul(UNITY_MATRIX_MVP, v.position);
   output.normal = normalize(mul(v.normal, unity_WorldToObject));
```
Fragment:
```HLSL
float4 fragmentShader(vsOut psIn) : SV_Target {
    float4 AmbientLight = UNITY_LIGHTMODEL_AMBIENT;

    float4 LightDirection = normalize(_WorldSpaceLightPos0);

    float4 DiffuseTerm = saturate(dot(LightDirection, psIn.normal));
    float4 DiffuseLight = DiffuseTerm * _LightColor0;

    return AmbientLight + DiffuseLight;
}
```
We take the _UNITY_LIGHTMODEL_AMBIENT_ to have ambient light in our model.

To find out how much light is being diffused by the surface, we need to know find the dot product of the light direction and the normal of the surface. Dot product literally means "how much of v1 goes in v2". 

Then, we _saturate_ the result. Saturating means we force its value to range from 0 to 1. We could also use the `DotClamped(v1, v2)` function, stored in _UnityStandardBRDF.cginc_, instead of `saturate(dot(v1, v2))`. They are equivalent.

This is called the [Lambertian reflectance](https://en.wikipedia.org/wiki/Lambertian_reflectance), which is often used in 3D graphics to compute diffuse light.

![Diffuse Light Lambert Representation](http://arlab.me.iastate.edu/images/lambert.jpg)

**NOTE:** The _UNITY_LIGHTMODEL_AMBIENT_ is a legacy variable now, and shouldn't be used. Check the _Olsyx Tool Bag_ to get how to deal with ambient light.

### Specular Light
[Each feature's code explained as snippets]

## Sources
* [CatlikeCoding Rendering Tutorials](http://catlikecoding.com/unity/tutorials/)

