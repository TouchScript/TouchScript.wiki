In this tutorial you will learn how to set up a basic scene using TouchScript and use [Tap Gesture](Gestures) to handle user interaction.

This tutorial assumes some **C#** knowledge.  
If you are more comfortable with **UnityScript (JS)** please read the same tutorial but which uses UnityScript: [Tap Gesture (JS)](Tutorial.-Tap-Gesture-(JS).).

*This example was originally created by [@mholub](https://github.com/mholub).*

## Preparing the scene
**(1)** First of all we need to create a new scene. You will need a plane with a collider, a camera, directional light and a cube with ```BoxCollider``` and ```Rigidbody``` attached to it.

![](https://raw.github.com/wiki/TouchScript/TouchScript/tutorials/images/Tap-Gesture/1.png)

***

**(2)** Create a GameObject and call it **TouchScript**. It doesn't have to be called this way, but it's usually better to give appropriate names to objects to be able to find them later. TouchScript has several optional components, it doesn't matter where in the scene you place them but a good practice is to attach all of them to an object named **TouchScript** (the one we have just created).

***

**(3)** Add a [MouseInput](MouseInput) to test the scene on your PC and a [MobileInput](MobileInput) if you want to test on a mobile device. 

> Note: if you don't add any input, when you run a scene MouseInput or MobileInput will be added automatically.  
But it's a good practice to specify and configure inputs beforehand.

![](https://raw.github.com/wiki/TouchScript/TouchScript/tutorials/images/Tap-Gesture/2.png)

Update: [MouseInput] and [Mobile Input] are now deprecated. In the newer versions of TouchScript, you just need to add [Standard Input] to the TouchScript object.

***

**(4)** Add *TouchScript/Prefabs/Touch Debugger* prefab to visualize your touches on the screen.

![](https://raw.github.com/wiki/TouchScript/TouchScript/tutorials/images/Tap-Gesture/3.png)

Now you can run the scene and click around the screen. You will see debug circles where your touches land.  
*In a new version touch circles may be different.*

![](https://raw.github.com/wiki/TouchScript/TouchScript/tutorials/images/Tap-Gesture/4.png)

> Note: you can simulate multitouch input with [mouse](MouseInput) by pressing and holding **ALT** while clicking on the screen.

## Adding TapGesture

**(5)** Now we can add [TapGesture](Gestures) to the cube to make it interactive. Select the cube and either go to *Component / TouchScript / Gestures / Tap Gesture* or press *Add Component* button and type ```Tap Gesture```. When you add tap gesture your cube should look like this:

![](https://raw.github.com/wiki/TouchScript/TouchScript/tutorials/images/Tap-Gesture/5.png)

Please refer to [the manual](Gestures) to find out what all these parameters mean.

***

**(6)** Create a new script, we called it ```Tap_Breaker```. Attach it to the cube and open in an IDE.  
Please open the script's code from this repository and follow along: [Tap_Breaker.cs](https://github.com/TouchScript/TouchScript/blob/develop/UnityPackages/TouchScript/Assets/TouchScript/Examples/General/Tap/Scripts/Tap_Breaker.cs).

Update: the file no longer exists. you can see a related script with all the necessary code in "Taps" example.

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

**(9)** After that, we'll subscribe to TapGesture's ```Tapped``` event. This event is dispatched when gesture is recognized. All built-in gestures have special events which are dispatched when they are recognized. Also, you can subscribe to ```StateChanged``` event and check that the new state equals to ```GestureState.Recognized```.    
[Read more about gestures and states](Gestures).  

It's a good practice to unsubscribe from events when you don't need them anymore. That's what we are doing in ```OnDisable``` method.

```csharp
private void OnEnable()
{
    // subscribe to gesture's Tapped event
    GetComponent<TapGesture>().Tapped += tappedHandler;
}

private void OnDisable()
{
    // don't forget to unsubscribe
    GetComponent<TapGesture>().Tapped -= tappedHandler;
}
```

***

**(10)** Now let's add ```tappedHandler```.

```csharp
private void tappedHandler(object sender, EventArgs e)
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
```

The code just replaces our cube with 8 smaller cubes and applies random forces to them.

Now you can run your scene and try clicking the cubes. You will probably end up with something like this:

![](https://raw.github.com/wiki/TouchScript/TouchScript/tutorials/images/Tap-Gesture/6.png)

> Note: the scene will work fine with multitouch input. You can either publish it to a mobile device or [use your phone/tablet to test it remotely](Testing-multitouch-on-a-PC).

> Note: If you are using this on a 2d project, don't forget to add [Camera Layer 2d] script to the main camera.

## Using hit information

There are situations when you don't only want to know that a user tapped an object, but where exactly this tap happened. Let's take a look how to get this information.

**(11)** Add a **TapGesture** to the plane in the scene. We will make that when you tap on it a new cube is spawned above the touch point.

***

**(12)** Create a new script, we called it ```Tap_Spawner```. Add it to your plane. Open the script in an IDE.  
Please open the script's code from this repository and follow along: [Tap_Spawner.cs](https://github.com/TouchScript/TouchScript/blob/develop/UnityPackages/TouchScript/Assets/TouchScript/Examples/General/Tap/Scripts/Tap_Spawner.cs).

***

**(13)** First, we will need to add several properties:

```csharp
public Transform CubePrefab;
public Transform Container;
public float Scale = .5f;
```

We will need a cube prefab to clone, a container not to clog our scene hierarchy with cloned objects, and a starting scale of cloned cubes. Return to your scene, create a prefab of your cube on the scene, assign it to ```CubePrefab``` property and return back to the script.

***

**(14)** Next, we will need to subscribe to ```Tapped``` event.

```csharp
private void OnEnable()
{
    GetComponent<TapGesture>().Tapped += tappedHandler;
}

private void OnDisable()
{
    GetComponent<TapGesture>().Tapped -= tappedHandler;
}
```

***

**(15)** And add the actual event handler.

```csharp
private void tappedHandler(object sender, EventArgs e)
{
    var gesture = sender as TapGesture;
    ITouchHit hit;
    gesture.GetTargetHitResult(out hit);
    var hit3d = hit as ITouchHit3D;
    if (hit3d == null) return;

    Color color = new Color(Random.value, Random.value, Random.value);
    var cube = Instantiate(CubePrefab) as Transform;
    cube.parent = Container;
    cube.name = "Cube";
    cube.localScale = Vector3.one*Scale*cube.localScale.x;
    cube.position = hit3d.Point + hit3d.Normal*2;
    cube.renderer.material.color = color;
}
```

You should pay attention to several moments here.

First, using ```gesture.GetTargetHitResult(out hit);``` method we get information about where the object was actually hit when the gesture was recognized. This information is passed around in ```ITouchHit``` objects.

Second, as we actually know that our plane object is in 3d we can assume that ```hit``` will be of type ```ITouchHit3D``` and cast it to this type: ```var hit3d = hit as ITouchHit3D;```.

> Note: TouchScript can work with various touch sources and various touch targets. Apart from 3D objects in your scene you can have other touchable objects. But, it's a more advanced topic and won't be covered here.

And the last, we use information from ```hit3d``` to position our newly created cube: ```cube.position = hit3d.Point + hit3d.Normal*2;```.  
As you see, ```ITouchHit3D``` gives us actual hit point and normal in this point.

> Note: you should never save ```ITouchHit``` objects in your code, because they might be reused internally by the library.

***

Now, when you tap on the plane you get cubes spawned right where you tapped.

## Conclusion
In this tutorial you have learned how to set up a basic TouchScript scene and how to use **TapGesture**.