In TouchScript all gesture recognition is done by objects which inherit from [Gesture](https://github.com/InteractiveLab/TouchScript/blob/develop/TouchScript/Gestures/Gesture.cs) class.  
Gestures are **Monobehaviours**, they are attached to **GameObjects** in scene and they receive touch input from [TouchManager](TouchManager).

## What is a Gesture
A gesture can be either discrete or continuous. 

**Discrete** gestures are recognized and immediately reset afterwards. An example of a discrete gesture is tap gesture. Which fires when user taps an object.

**Continuous** gestures continue to send events when they are recognized. An example of a continuous gesture is pan gesture. It begins when movement starts and continues to dispatch delta changes afterwards.

A gesture is a state machine. It gets touch input and changes state when it recognizes the pattern it was made to recognize. A gesture can be in one of the following states:
- **Possible** — gesture is possible and hasn't recognized its pattern yet,
- **Began** — **continuous** gesture has begun,
- **Changed** — **continuous** gesture updated,
- **Ended** — **continuous** gesture ended,
- **Cancelled** — gesture was cancelled by the system,
- **Failed** — gesture failed to recognize its pattern or was forced to fail by another gesture,
- **Recognized** — **discrete** gesture recognized its pattern.

If you want to know more about how gestures work, please read [this article](The-Journey-of-a-Touch-Point).

## Gestures bundled with TouchScript
TouchScript includes the following gestures.

**DISCRETE**:

1. [Tap Gesture](https://github.com/InteractiveLab/TouchScript/blob/develop/TouchScript/Gestures/TapGesture.cs) (discrete) — recognizes a single/double/tripple tap.
1. [Press Gesture](https://github.com/InteractiveLab/TouchScript/blob/develop/TouchScript/Gestures/PressGesture.cs) (discrete) — recognizes when a user presses an object, i.e. when the first touch lands on it. *Is automatically friendly with any other gesture*.
1. [Release Gesture](https://github.com/InteractiveLab/TouchScript/blob/develop/TouchScript/Gestures/ReleaseGesture.cs) (discrete) — recognizes when a user releases an object, i.e. when the last touch is lifted off. *Is automatically friendly with any other gesture*.
1. [LongPress Gesture](https://github.com/InteractiveLab/TouchScript/blob/develop/TouchScript/Gestures/LongPressGesture.cs) (discrete) — recognizes when a user holds touches on an object for a specific time interval.
1. [Flick Gesture](https://github.com/InteractiveLab/TouchScript/blob/develop/TouchScript/Gestures/FlickGesture.cs) (discrete) — recognizes a flick gesture in any direction.

**CONTINUOUS:**

1. [Meta Gesture](https://github.com/InteractiveLab/TouchScript/blob/develop/TouchScript/Gestures/MetaGesture.cs) (continuous) — redispatches all touch events for an object it is attached to as separate events. If you are considering to use *MetaGesture* it's usually better to create a custom gesture instead.
1. [Simple Pan Gesture](https://github.com/InteractiveLab/TouchScript/blob/develop/TouchScript/Gestures/Simple/SimplePanGesture.cs)  / [Pan Gesture](https://github.com/InteractiveLab/TouchScript/blob/develop/TouchScript/Gestures/PanGesture.cs)  (continuous) — recognizes a pan gesture.
1. [Simple Scale Gesture](https://github.com/InteractiveLab/TouchScript/blob/develop/TouchScript/Gestures/Simple/SimpleScaleGesture.cs) / [Scale Gesture](https://github.com/InteractiveLab/TouchScript/blob/develop/TouchScript/Gestures/ScaleGesture.cs)(continuous) — recognizes a scale gesture.
1. [Simple Rotate Gesture](https://github.com/InteractiveLab/TouchScript/blob/develop/TouchScript/Gestures/Simple/SimpleScaleGesture.cs) / [Rotate Gesture](https://github.com/InteractiveLab/TouchScript/blob/develop/TouchScript/Gestures/ScaleGesture.cs) (continuous) — recognizes a rotate gesture.

While _PanGesture_, _ScaleGesture_ and _RotateGesture_ divide points into clusters and work with clusters' centers, which is good strategy on large touch devices, for small or mobile devices you should use their *Simple* variants. _SimplePanGesture_, _SimpleScaleGesture_ and _SimpleRotateGesture_ use only first two touches to perform their operations saving on some unnecessary calculations.

## Working with gestures
When you add a **Gesture** to a **GameObject**, next you need to subscribe to its ```StateChanged``` event.

- If you use **C#** you just add an event handler like this:  
```gesture.StateChanged += gestureStateChangedHandler;```.  
Where the handler method must have the following signature:  
```void gestureStateChangedHandler(object sender, GestureStateChangeEventArgs e)```.  
```GestureStateChangeEventArgs``` has *State* and *PreviousState* properties.
- If you use **UnityScript**, first, you need to make sure that **Use SendMessage** check box is checked on the gesture. After that you need to declare a method in your script with signature ```OnGestureStateChanged(sender:Gesture):void``` which will be called every time the gesture changes state. To find out the current state use ```sender.State``` property.

Example code:

```csharp
private void OnEnable()
{
    GetComponent<TapGesture>().StateChanged += tapStateChangedHandler;
}

private void OnDisable()
{
    GetComponent<TapGesture>().StateChanged -= tapStateChangedHandler;
}

private void tapStateChangedHandler(object sender, GestureStateChangeEventArgs e)
{
    if (e.State == Gesture.GestureState.Recognized)
    {
    }
}
```
For more info about handling state changes look at [Tutorials section](Tutorials).

## Making gestures work together
Usually when a gesture recognizes it stops all other gestures on the same GameObject from recognizing. The gesture which starts first gets exclusive rights. It's a good way to make sure that, for example, Pan Gesture stops Tap Gesture from recognizing.

But sometimes you want two or more gestures work together. Such gestures are called **Friendly** within the library.  
There are two ways to make gestures friendly:

1. Add one to another one's **Friendly Gestures** list in inspector by dragging and dropping.
2. Call ```gesture1.AddFriendlyGesture(gesture2);```.

It doesn't matter what gesture you added to another one's Friendly Gestures list. If one gesture is friendly with another, the second one will automatically be friendly with the first one.

## Requiring a gesture to fail
If you want gesture A to recognize only when gesture B fails you can set B to A's ```RequireGestureToFail``` in inspector or via script. In this case gesture A won't recognize until gesture B fails.

It's a way to implement single and double taps on the same object.

But this behavior adds some delay to taps because double tap must fail first.

## Precise control for gesture recognition
Every gesture has ```IGestureDelegate Delegate``` property. [IGestureDelegate](https://github.com/InteractiveLab/TouchScript/blob/develop/TouchScript/Gestures/IGestureDelegate.cs) is an interface which allows an external object to control a gesture.

If **Delegate** is set it get's asked every time a gesture wants to do something:
- ```bool ShouldReceiveTouch(Gesture gesture, ITouch touch);``` is called when a new touch is going to be added to the gesture. You can discard this touch if you want.
- ```bool ShouldBegin(Gesture gesture);``` is called when the gesture is about to begin. You can prevent it from beginning.
- ```bool ShouldRecognizeSimultaneously(Gesture first, Gesture second);``` is called when two gestures want to work simultaneously. Usually this is ruled by *Friendly Gestures* property, but you can override this behavior using a *Delegate*.

## Writing your own gestures
Please [refer to this tutorial](Tutorial.-Writing-a-Custom-Gesture.) if you want to write your own gesture.