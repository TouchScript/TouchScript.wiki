TouchScript comes with many example scenes, each of those demonstrates how to use various framework features.

## Camera
### This example demonstrates how to use
- ScreenTransformGesture,
- Pointer limits,
- FullscreenLayer.

### Interaction
- Drag with one finger to move the camera,
- Drag with 2+ fingers to rotate the camera,
- Pinch to zoom,
- Rotate with 2 fingers to rotate around Z axis.

### Explanation
**/Scene** GameObject has the main logic and 3 TouchScript components:
1. **FullscreenLayer** — layer which just gets all pointers without doing any raycasts into the scene and sets their target to the GameObject it is attached to, in this case **/Scene**. A FullscreenLayer is usually put in the bottom of layers hierarchy to catch all _remaining_ pointers, but in this example it is the only layer because we are not interested in "touching" any objects.
1. **ScreenTransformGesture** which has **Transform Type** set to `Translation` only and **Limit Pointers** to `1`. This gesture recognizes one-pointer pan movements only.
1. Another **ScreenTransformGesture** which has **Transform Type** to `Everything` and **Limit Pointers** to `>=2`. This gesture recognizes all two-pointer transforms.
1. **CameraController** subscribes to ScreenTransformGestures and controls camera movement like so:

```csharp
private void OnEnable()
{
    TwoFingerMoveGesture.Transformed += twoFingerTransformHandler;
    ManipulationGesture.Transformed += manipulationTransformedHandler;
}

private void OnDisable()
{
    TwoFingerMoveGesture.Transformed -= twoFingerTransformHandler;
    ManipulationGesture.Transformed -= manipulationTransformedHandler;
}

private void manipulationTransformedHandler(object sender, System.EventArgs e)
{
    var rotation = Quaternion.Euler(ManipulationGesture.DeltaPosition.y/Screen.height*RotationSpeed,
        -ManipulationGesture.DeltaPosition.x/Screen.width*RotationSpeed,
        ManipulationGesture.DeltaRotation);
    pivot.localRotation *= rotation;
    cam.transform.localPosition += Vector3.forward*(ManipulationGesture.DeltaScale - 1f)*ZoomSpeed;
}

private void twoFingerTransformHandler(object sender, System.EventArgs e)
{
    pivot.localPosition += pivot.rotation*TwoFingerMoveGesture.DeltaPosition*PanSpeed;
}
```

## Checkers
### This example demonstrates how to use
- TransformGesture,
- PinnedTransformGesture,
- Transformer,
- OverHelper,
- StandardLayer,
- GestureManager.Instance.GlobalGestureDelegate.

### Interaction
- Drag a figure to move it,
- Drag the board to rotate it,
- Hold <space> to disable gestures on all but one piece.

### Explanation
**/Scene/Camera** GameObject has a **StandardLayer** with all options disabled but `Hit 3D Objects` in **Hit test options** property to raycast only for 3D objects in the scene, since this scene doesn't have any 2D or UI objects.

**/Scenes/Board** GameObject has two components attached:
1. **PinnedTransformGesture** which has **Transform Type** set to `Rotation` and **Projection** to `XZ Plane` which is the ground plane. It means that this gesture will project screen pointers onto this plane and calculate all transformations within this plane.
1. **Board** which listens to PinnedTransformGesture's events and rotates the board like so:

```csharp
private void OnEnable()
{
    gesture = GetComponent<PinnedTransformGesture>();
    gesture.Transformed += transformedHandler;
}

private void OnDisable()
{
    gesture.Transformed -= transformedHandler;
}

private void transformedHandler(object sender, System.EventArgs e)
{
    transform.localRotation *= Quaternion.AngleAxis(gesture.DeltaRotation, gesture.RotationAxis);
}
```

**/Scene/Board/Container/CheckerDark** GameObjects have the following components attached:
1. **TransformGesture** which has **Transform Type** set to `Translation` and **Projection** to `XZ Plane`.
1. **Transformer** which listens to TransformGesture's events and moves the object.
1. **OverHelper** which dispatches an event when a pointer is over the object.
1. **Highlight** which listens to OverHelper's events and changes the object color.
1. **Checker** which listens to TransformGesture's events and disables or enables Rigidbody on this object, while actual movement is done by Transformer component.

**/scene** GameObject has **Exclusive** component attached to it which implements `IGestureDelegate` interface and assigns itself to `GestureManager.Instance.GlobalGestureDelegate`. When a user presses `Space` this component prevents all gestures starting except the ones on `Target` GameObject using this code:

```csharp
public bool ShouldBegin(Gesture gesture)
{
    if (exclusive) return gesture == Target;
    return true;
}

public bool ShouldReceivePointer(Gesture gesture, Pointer pointer)
{
    if (exclusive) return gesture == Target;
    return true;
}
```

## Colors
### This example demonstrates how to use
- 2D objects,
- Gesture.Cancel() to cancel a gesture and return its pointers to the system.

### Interaction
- Drag circles around. When overlapped they will spawn another circle of combined volume,
- Use two fingers to scale circles.

### Explanation
**/Scene/Camera** GameObject has a **StandardLayer** with all options disabled but `Hit 2D Objects` in **Hit test options** property to raycast only for 2D objects in the scene, since this scene doesn't have any 3D or UI objects.

**Circle prefab** has the following components attached:
1. **TransformGesture** with **Transform Type** set to `Everything` so a user can move, scale and rotate circles (though rotating circles doesn't really make much sense).
1. **Transformer** which listens to TransformGesture's events.
1. **Circle** which handles circles intersection in `OnTriggerEnter2D` and uses this code to cancel currently active TransformGesture:

```csharp
GetComponent<TransformGesture>().Cancel(true, true);
```

**(true, true)** means that the pointers should be returned to the system, like they were just pressed. At this point cancelled pointers are caught by the new (bigger) circle and its **TransformGesture** so the user can continue moving and resizing the new circle.