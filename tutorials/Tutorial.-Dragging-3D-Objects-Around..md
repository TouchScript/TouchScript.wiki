In this tutorial you will learn how to use *PanGesture* to move 3D objects in transform hierarchy.

## Preparing the scene
**(1)** First, we will need a new scene. At the end the scene should look like this: 3 floating objects with green buttons (instances of the same prefab), *Touch Debugger* and 2 input sources.

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/tutorials/images/Dragging-3D-Objects-Around/1.png)

We are going to make these objects interactive, but first let's add necessary TouchScript objects.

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

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/tutorials/images/Dragging-3D-Objects-Around/5.png)

> Note: you can simulate multitouch input with [mouse](MouseInput) by pressing and holding **ALT** while clicking on the screen.

***

**(5)** Now, let's add a *CameraLayer* to our camera. A camera layer is used to "see" which objects in the scene can be touched. If you don't add a layer to your scene, TouchScript will create one for you and put it on main camera.

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/tutorials/images/Dragging-3D-Objects-Around/2.png)

[Read more about layers.](Layers)

## Creating a button
**(6)** Let's create a simple 3D button which reacts on touches. For this purpose we will need three gestures: *PressGesture*, *ReleaseGesture* and *TapGesture*. Add them to a green button you created earlier.

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/tutorials/images/Dragging-3D-Objects-Around/3.png)

***

**(7)** Next, we'll need to create a script for this button. Create a new script, call it **Pan_Button.cs** and add to your button. Put this code in the script:

```csharp
public class Pan_Button : MonoBehaviour
{
    private float startY;

    private void Awake()
    {
        startY = transform.localPosition.y;
    }

    private void OnEnable()
    {
        GetComponent<PressGesture>().Pressed += pressedHandler;
        GetComponent<ReleaseGesture>().Released += releasedHandler;
    }

    private void OnDisable()
    {
        GetComponent<PressGesture>().Pressed -= pressedHandler;
        GetComponent<ReleaseGesture>().Released -= releasedHandler;
    }

    private void releasedHandler(object sender, EventArgs e)
    {
        transform.localPosition = new Vector3(0, startY, 0);
    }

    private void pressedHandler(object sender, EventArgs e)
    {
        transform.localPosition = new Vector3(0, startY - transform.localScale.y * .9f, 0);
    }
}
```

This code subscribes to *PressGesture* and *ReleaseGesture* to get notified when these gestures are recognized. And moves the button down (when pressed) and up (when released). 

Press **Play** and try to click on buttons.

***

**(8)** Now it's time to set up a reaction to button presses.

Create a new script, call it **Pan_Object.cs** and attach it to button's container. The object on the screenshot which holds both *Button* and *Base*. Put this code in the script:

```csharp
public class Pan_Object : MonoBehaviour
{
    private Quaternion targetRotation;

    private void Awake()
    {
        targetRotation = transform.localRotation;
    }

    private void OnEnable()
    {
        transform.FindChild("Button").GetComponent<TapGesture>().Tapped += tapStateChangeHandler;
    }

    private void OnDisable()
    {
        transform.FindChild("Button").GetComponent<TapGesture>().Tapped -= tapStateChangeHandler;
    }
	
    void Update ()
    {
        transform.localRotation = Quaternion.Lerp(transform.localRotation, targetRotation, .1f);
    }

    private void tapStateChangeHandler(object sender, EventArgs e)
    {
        targetRotation = Quaternion.Euler(0, 90, 0) * targetRotation;
    }
}
```

This script gets *TapGesture* from **Button** and subscribes to its ```Tapped``` event. So, when a user taps on the button this script rotates the object it is attached to.

## Moving objects around
**(9)** Add **SimplePanGesture** and **Transformer2D** to the container object you added the last script to.

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/tutorials/images/Dragging-3D-Objects-Around/4.png)

Notice *SimplePanGesture's* properties. You need to set **Projection Type** to **Global** and **Projection Normal** to **(0, 1, 0)**. This is the direction of normal vector of the plane the object will move in 3D space. *Global Projection Type* means that the normal vector is in world coordinates. The other options are: *Local* and *Camera*.

**Transformer2D** is a behavior which subscribes to Pan/Scale/Rotate gestures and transforms target object accordingly. In this tutorial we use it to move our objects.

Try to move objects around and press green buttons. Notice that you can drag an object by touching its button.

## Conclusion
This tutorial shows how TouchScript works with gestures in transform hierarchy.  
You should pay attention to two important aspects:

1. You can drag objects by pressing green buttons. This is what most of the other touch libraries can't do right. This is possible because
 - *TapGesture* fails when *SimplePanGesture* recognizes,
 - Buttons with *TapGesture* attached are children of Button containers, so touches from green buttons go up by hierarchy to their parent transforms.
2. Floating objects are completely independent. You can interact with them at the same time, TouchScript makes gesture recognition in transform hierarchy extremely easy.