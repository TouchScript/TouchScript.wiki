This section describes how a touch originated at user's finger gets to a gesture.

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/images/The-Journey-of-a-Touch-Point/1.png)

First, a touch comes to an [Input Source](Input-Sources). It doesn't matter what touch-enabled device is used, it might be [mouse](Mouse-Input) or a fake touch generating script. All input sources have [CoordinatesRemapper](Remapping-Coordinates-From-an-Input-Source) property which may contain an instance of [ICoordinatesRemapper](Remapping-Coordinates-From-an-Input-Source). In this case all touch points go through it before getting to [TouchManager](Touch Manager).

> Remappers are used when an input device isn't aligned to the screen correctly.  
> It might be necessary to rotate or scale data to match the screen.

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/images/The-Journey-of-a-Touch-Point/2.png)

Since many touch events can theoretically arrive between frames, [TouchManager](Touch Manager) keeps them in buffers till the next Update. During the next Update all messages are processed and the following events are dispatched in the following order:

1. **FrameStarted**
1. **TouchesBegan**
1. **TouchesMoved**
1. **TouchesEnded**
1. **TouchesCancelled**
1. **FrameFinished**

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/images/The-Journey-of-a-Touch-Point/3.png)

Before dispatching **TouchesBegan** [TouchManager](Touch Manager) goes through all instances of [TouchLayer[(Layers) in the scene to determine if one of them wants to take the touch.

The most used layer type is [CameraLayer](Layers). It checks if a ray originated from camera's position hits any collider in the scene. If it does the system checks if there are any instances of [HitTest](Modifying-Hits) attached to target object. They can intercept successful raycasts and modify them. For example [Untouchable](Modifying-Hits) makes it impossible to touch an object.

Another layer type is [ScaleformLayer](Scaleform). It transfers all touch points to ActionScript where Flash version of TouchScript gets them through ScaleformInput.

[Layer](Layers) which takes a touch sets its Layer and Target properties.

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/images/The-Journey-of-a-Touch-Point/4.png)

When **Target** is determined, touch point goes to [GestureManager](Gestures) with **TouchesBegan** event. [GestureManager](Gestures) checks if any gesture on the target or in its transform hierarchy is interested in this touch. This process is a bit tricky.

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/images/The-Journey-of-a-Touch-Point/5.png)

For example we have an interface shown on the image above with nested boxes. When user touches box **E** the system looks for all the gestures on boxes from the root object to the **Target** which are able to receive touch points (in this case boxes **E**, **C** and **A**). If there's no active gesture in the graph containing the **Target**, all gestures get the touch until one of them changes its state to [Recognized](Gestures) or [Began](Gestures).

So, let's assume that some gesture on box **E** got this touch point and started. It now owns this touch point and all other gestures in the graph which are not friendly to this gesture and returned true from `CanBePreventedByGesture(gesture)` will be forced to fail and reset.

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/images/The-Journey-of-a-Touch-Point/6.png)

Now user touches box **C** which is a parent container of box **E**. The system once again grabs all gestures on yellow boxes but checks them against all the gestures on green boxes. In this case a gesture on box **E** is active and prevents all gestures starting from **C** and up from beginning.

To make gestures in hierarchy work together we need to add one to another's [Friendly gestures property](Gestures) in inspector or via `AddFriendlyGesture(gesture)` method. If gestures are friendly they can share owned touch points.

When **TouchesMoved**, **TouchesEnded** or **TouchesCancelled** events occur, the process is much simpler since only gestures which own touch points from an event will be notified.

_So, that's how a touch point goes all the way from an input device to gestures._