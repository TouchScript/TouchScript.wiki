In this tutorial you will learn how to use *PanGesture* to move 3D objects in transform hierarchy.

## Preparing the scene
**(1)** First, we will need a new scene. Please follow [Preparing the scene](Tutorial.-Tap-Gesture.#wiki-preparing-the-scene) section of the previous tutorial to create necessary TouchScript objects.

But this time the scene should look like this: 3 floating objects with green buttons, *Touch Debugger* and 2 input sources.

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