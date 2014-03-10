In this tutorial you will learn how to use *PanGesture* to move 3D objects in transform hierarchy.

## Preparing the scene
**(1)** First, we will need a new scene. Please follow [Preparing the scene](Tutorial.-Tap-Gesture.#wiki-preparing-the-scene) section of the previous tutorial to create necessary TouchScript objects.

But this time the scene should look like this: 3 floating objects with green buttons (instances of the same prefab), *Touch Debugger* and 2 input sources.

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/tutorials/images/Dragging-3D-Objects-Around/1.png)

We are going to make these objects interactive.

**(2)** Now, let's add a *CameraLayer* to our camera. A camera layer is used to "see" which objects in the scene can be touched. If you don't add a layer to your scene, TouchScript will create one for you and put it on main camera.

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/tutorials/images/Dragging-3D-Objects-Around/2.png)

[Read more about layers.](Layers)

## Creating a button
**(3)** Let's create a simple 3D button which reacts on touches. For this purpose we will need three gestures: *PressGesture*, *ReleaseGesture* and *TapGesture*. Add them to a green button you created earlier.

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/tutorials/images/Dragging-3D-Objects-Around/3.png)

**(4)** Next, we'll need to create a script for this button. Create a new script, call it **Pan_Button.cs** and add to your button. Put this code in the script:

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
        GetComponent<PressGesture>().StateChanged += pressStateChangeHandler;
        GetComponent<ReleaseGesture>().StateChanged += releaseStateChangeHandler;
    }

    private void OnDisable()
    {
        GetComponent<PressGesture>().StateChanged -= pressStateChangeHandler;
        GetComponent<ReleaseGesture>().StateChanged -= releaseStateChangeHandler;
    }

    private void releaseStateChangeHandler(object sender, GestureStateChangeEventArgs e)
    {
        if (e.State == Gesture.GestureState.Recognized)
        {
            transform.localPosition = new Vector3(0, startY, 0);
        }
    }

    private void pressStateChangeHandler(object sender, GestureStateChangeEventArgs e)
    {
        if (e.State == Gesture.GestureState.Recognized)
        {
            transform.localPosition = new Vector3(0, startY - transform.localScale.y * .9f, 0);
        }
    }
}
```

This code subscribes to *PressGesture* and *ReleaseGesture* to get notified of ```StateChanged``` events. And uses these events to move the button down (on press) and up (on release). 

Press **Play** and try to click on buttons.

**(5)** Now it's time to set up a reaction to button presses.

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
        transform.FindChild("Button").GetComponent<TapGesture>().StateChanged += tapStateChangeHandler;
    }

    private void OnDisable()
    {
        transform.FindChild("Button").GetComponent<TapGesture>().StateChanged -= tapStateChangeHandler;
    }
	
    void Update()
    {
        transform.localRotation = Quaternion.Lerp(transform.localRotation, targetRotation, .1f);
    }

    private void tapStateChangeHandler(object sender, GestureStateChangeEventArgs e)
    {
        if (e.State == Gesture.GestureState.Recognized)
        {
            targetRotation = Quaternion.Euler(0, 90, 0) * targetRotation;
        }
    }
}
```

This script gets *TapGesture* from **Button** and subscribes to its ```StateChanged``` event. So, when a user taps on the button this script rotates the object it is attached to.

## Moving objects around
**(6)** Add **SimplePanGesture** and **Transformer2D** to the container object you added the last script to.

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
