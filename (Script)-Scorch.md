### What does it do?
It will increase the value of a shader attribute from 0 to 1 while the _Space_ key is down. 

![Scorch Me](https://github.com/Darkatom/Olsyx-Shader-Lab/blob/master/Screenshots/scorch-me.gif)

It is called _Scorch_ because it was originally created to animate my [Transition Shader](/Darkatom/Olsyx-Shader-Lab/wiki/(Shader)-Transition), which was intended to simulate an object getting scorched.

## Code
First, we need to store the material. In this case, the script is a component of the very object:
```C#
mat = GetComponent<Renderer>().material;
```

In the Update we will check if the material should be changed. In this case, we checked if the _Space key_ was pressed. Then:

```C#
if (currentScorch < 1) {
    currentScorch += (float) Math.Abs(Math.Sin(Time.deltaTime));
    if (currentScorch > 1)
        currentScorch = 1;
        mat.SetFloat("_TransitionValue", currentScorch);
    }
}
```
The variable _currentScorch_ is increased by adding `|sin(deltaTime)|`. We take the absolute value of the function to avoid the negative values of the sinus. 

Its value is assigned to the shader's _\_TransitionValue_ variable, which will handle the transition from healthy to scorched object.

Once it reaches a value greater than 1, we stop adding and stop setting the shader. This range could be scaled to the shader's necessities. 
