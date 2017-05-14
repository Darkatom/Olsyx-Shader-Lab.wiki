### Introduction
A series of shaders that only manage one type of light. These would be _Ambient_, _Diffuse_ and _Specular_ light contributions. These are the baby steps to learning how to shader.

You may use the _Olsyx Tool Bag_ functions to achieve these effects.

## Ambient Light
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

## Diffuse Light
Vertex:
```HLSL
   output.position = mul(UNITY_MATRIX_MVP, vertex.position);
   output.normal = normalize(mul(vertex.normal, unity_WorldToObject));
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
We take the _UNITY_LIGHTMODEL_AMBIENT_ to get the ambient light in the scene.

To find out how much light is being diffused by the surface, we need to know find the dot product of the light direction and the normal of the surface. Dot product literally means "how much of v1 goes in v2". 

Then, we _saturate_ the result. Saturating means we force its value to range from 0 to 1. We could also use the `DotClamped(v1, v2)` function, stored in _UnityStandardBRDF.cginc_, instead of `saturate(dot(v1, v2))`. They are equivalent.

This is called the [Lambertian reflectance](https://en.wikipedia.org/wiki/Lambertian_reflectance), which is often used in 3D graphics to compute diffuse light.

![Diffuse Light Lambert Representation](http://arlab.me.iastate.edu/images/lambert.jpg)

The resulting value will be somewhere between 0 a 1. Multiplying it by _\_LightColor0_ we color it with the first directional light on the scene.

**NOTE:** The _UNITY_LIGHTMODEL_AMBIENT_ is a legacy variable now, and shouldn't be used. Check the _Olsyx Tool Bag_ to get how to deal with ambient light.

## Specular Light
Vertex:
```HLSL
    output.screenPosition = mul(UNITY_MATRIX_MVP, vertex.position);
    output.position = vertex.position;
    output.normal = normalize(mul(vertex.normal, unity_WorldToObject));
```
Fragment:
```HLSL
float4 fragmentShader(vsOut psIn) : SV_Target {
    float4 ambientLight = UNITY_LIGHTMODEL_AMBIENT;

    float4 lightDirection = normalize(_WorldSpaceLightPos0);

    float4 diffuseTerm = saturate(dot(lightDirection, psIn.normal));
    float4 diffuseLight = diffuseTerm  * _SurfaceColor * _LightColor0;

    float4 cameraPosition = normalize(float4(_WorldSpaceCameraPos, 1) - psIn.position);

    // Blinn-Phong
    float4 halfVector = normalize(lightDirection + cameraPosition);
    float4 specularTerm = pow(saturate(dot(psIn.normal, halfVector)), _ReflectionFactor);

    return ambientLight + diffuseLight + specularTerm;
}
```
First, we calculate the Lambertian reflectance to get the diffuse light on our model (see section above). We multiply it with the surface color to get the final albedo on the model. In this case, we are not using textures.

To calculate the specular light on the model's surface, we need to know the camera position. That is, from what position are we looking at the model. The specular light is the light that is thrown our way, being at its fullest at the center of its reflection.

In this case, we use the [Blinn Phong shading model](https://en.wikipedia.org/wiki/Blinn%E2%80%93Phong_shading_model) to get the specular light.

Our half vector will be the normalized vector of adding the light direction and the camera position. The specular light will be the saturated dot product of the surface normal and the half vector to the power of its reflectance. 

![Specular Light](https://coolcodea.files.wordpress.com/2013/09/specularity.gif)

Simply explained: we need to know how much of the half vector between the light direction and our camera position goes into the normal of the surface. Clamped to a range from 0 (nothing) to 1 (all of it) will tell us the intensity of the specular light coming from that particular point. The specular value will be that intensity to the power of the surface reflectance value, which is often called smoothness, shinyness or glossiness.


**NOTE:** The _UNITY_LIGHTMODEL_AMBIENT_ is a legacy variable now, and shouldn't be used. Check the _Olsyx Tool Bag_ to get how to deal with ambient light.				

## Sources
* [CatlikeCoding Rendering Tutorials](http://catlikecoding.com/unity/tutorials/)
* [ARLab](http://arlab.me.iastate.edu) for the Lambertian reflectance model image, found in Google.
* [Coolcodea](https://coolcodea.files.wordpress.com) for the Specular light image, found in Google.
