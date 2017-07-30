TouchScript comes with many example scenes, each of those demonstrates how to use various framework features.

## Camera
This example demonstrates how to use:
- ScreenTransformGesture,
- Pointer limits,
- FulscreenLayer.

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