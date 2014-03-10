In this tutorial you will learn how to set up a basic scene using TouchScript and use [Tap Gesture](Gestures) to handle user interaction.

This tutorial assumes some **C#** knowledge.  
If you are more comfortable with **UnityScript (JS)** please read the same tutorial but which uses UnityScript: [Tap Gesture (JS)](Tutorial.- Tap-Gesture-(JS)).

*This example was originally created by [@mholub](https://github.com/mholub).*

## Preparing the scene
**(1)** First of all we need to create a new scene. You will need a plane with a collider, a camera, directional light and a cube with ```BoxCollider``` and ```Rigidbody``` attached to it.

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/tutorials/images/Tap-Gesture/1.png)

***

**(2)** Create a GameObject and call it **TouchScript**. It doesn't have to be called this way, but it's usually better to give appropriate names to objects to be able to find them later. TouchScript has several optional components, it doesn't matter where in the scene you place them but a good practice is to attach all of them to an object named **TouchScript** (the one we have just created).

***

**(3)** Add a [MouseInput](MouseInput) to test the scene on your PC and a [MobileInput](MobileInput) if you want to test on a mobile device. 

> Note: if you don't add any input, when you run a scene MouseInput or MobileInput will be added automatically.  
But it's a good practice to specify and configure inputs beforehand.

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/tutorials/images/Tap-Gesture/2.png)

***

**(4)** Add *TouchScript/Prefabs/Touch Debugger* prefab to visualize your touches on the screen.

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/tutorials/images/Tap-Gesture/3.png)

Now you can run the scene and click around the screen. You will see debug circles where your touches land.  
*In a new version touch circles may be different.*

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/tutorials/images/Tap-Gesture/4.png)

> Note: you can simulate multitouch input with [mouse](MouseInput) by pressing and holding **ALT** while clicking on the screen.

***

**(5)** Now we can add [TapGesture](Gestures) to the cube to make it interactive. Select the cube and either go to *Component / TouchScript / Gestures / Tap Gesture* or press *Add Component* button and type ```Tap Gesture```. When you add tap gesture your cube should look like this:

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/tutorials/images/Tap-Gesture/5.png)

Please refer to [the manual](Gestures) to find out what all these parameters mean.

***

**(6)** Create a new script, we called it ```Tap_Breaker```. Attach it to the cube and open in an IDE.  
Please open the script's code from this repository and follow along: [Tap_Breaker.cs](https://github.com/InteractiveLab/TouchScript/blob/develop/UnityPackages/TouchScript/Assets/TouchScript/Examples/General/Basic/Scripts/BasicExample_Breaker.cs).

***

**(7)** First, we will need a property to control the repelling force of broken cubes:

```csharp
public float Power = 10.0f;
```

***

**(8)** Then, we will add an array of positions which will be needed later when we will code logic to break our cube in 8 parts.

```csharp
private Vector3[] directions =
{
    new Vector3(1, -1, 1),
    new Vector3(-1, -1, 1),
    new Vector3(-1, -1, -1),
    new Vector3(1, -1, -1),
    new Vector3(1, 1, 1),
    new Vector3(-1, 1, 1),
    new Vector3(-1, 1, -1),
    new Vector3(1, 1, -1)
};
```

***

**(9)** After that, we'll subscribe to the gesture ```StateChanged``` event. This event is dispatched when a gesture changes state. We will be interested in one particular state which is called **Recognized**.  
[Read more about gestures and states](Gestures).  

It's a good practice to unsubscribe from events when you don't need them anymore. That's what we are doing in ```OnDisable``` method.

```csharp
private void OnEnable()
{
    // subscribe to gesture's state change event
    GetComponent<TapGesture>().StateChanged += tapStateChangedHandler;
}

private void OnDisable()
{
    // don't forget to unsubscribe
    GetComponent<TapGesture>().StateChanged -= tapStateChangedHandler;
}
```

***

**(10)** Now let's add ```tapStateChangedHandler```.

```csharp
private void tapStateChangedHandler(object sender, GestureStateChangeEventArgs e)
{
    // if gesture is recognized
    if (e.State == Gesture.GestureState.Recognized)
    {
    }
}
```

In the code the first thing we do is checking what state the gesture is in. As we mentioned before, we are interested in **Recognized** state. It means that our ```TapGesture``` recognized a tap.
[Read more about gestures and states](Gestures).  

Full code for ```tapStateChangedHandler``` function will look like this:

```csharp
private void tapStateChangedHandler(object sender, GestureStateChangeEventArgs e)
{
    // if gesture is recognized
    if (e.State == Gesture.GestureState.Recognized)
    {
        // if we are not too small
        if (transform.localScale.x > 0.05f)
        {
            Color color = new Color(Random.value, Random.value, Random.value);
            // break this cube into 8 parts
            for (int i = 0; i < 8; i++)
            {
                var obj = Instantiate(gameObject) as GameObject;
                var cube = obj.transform;
                cube.parent = transform.parent;
                cube.name = "Cube";
                cube.localScale = 0.5f * transform.localScale;
                cube.position = transform.TransformPoint(directions[i] / 4);
                cube.rigidbody.AddForce(Power * Random.insideUnitSphere, ForceMode.VelocityChange);
                cube.renderer.material.color = color;
            }
            Destroy(gameObject);
        }
    }
}
```

The code just replaces our cube with 8 smaller cubes and applies random forces to them.

Now you can run your scene and try clicking the cubes. You will probably end up with something like this:

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/tutorials/images/Tap-Gesture/6.png)