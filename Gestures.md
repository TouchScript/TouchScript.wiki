In TouchScript all gesture recognition is done by objects which inherit from [Gesture](https://github.com/TouchScript/TouchScript/blob/master/Source/Assets/TouchScript/Scripts/Gestures/Gesture.cs) class.  
Gestures are **Monobehaviours**, they are attached to **GameObjects** in scene and they receive touch input from [TouchManager](TouchManager).

In other words if you want an object to react to taps attach **TapGesture** to it.

## What is a Gesture
A gesture can be either discrete or continuous. 

**Discrete** gestures are recognized and immediately reset afterwards. An example of a discrete gesture is TapGesture. Which fires when user taps an object.

**Continuous** gestures continue to send events when they are recognized. An example of a continuous gesture is TransformGesture. It begins when movement starts and continues to dispatch delta changes afterwards.

A gesture is a state machine. It gets touch input and changes state when it recognizes the pattern it was made to recognize. A gesture can be in one of the following states:
- **Possible** — gesture is possible and hasn't recognized its pattern yet,
- **Began** — **continuous** gesture has begun,
- **Changed** — **continuous** gesture updated,
- **Ended** — **continuous** gesture ended,
- **Cancelled** — gesture was cancelled by the system,
- **Failed** — gesture failed to recognize its pattern or was forced to fail by another gesture,
- **Recognized** — **discrete** gesture recognized its pattern.

If you want to know more about how gestures work, please read [this article](The-Journey-of-a-Touch-Point).

## Working with gestures
After you add a **Gesture** to a **GameObject**, you should subscribe to its events. Most gestures have special events or send named messages when they are recognized. Also all of them dispatch ```StateChanged``` events. 

- If you use **C#** you just add an event handler like this:  
```gesture.StateChanged += gestureStateChangedHandler;```.  
Where the handler method must have the following signature:  
```void gestureStateChangedHandler(object sender, GestureStateChangeEventArgs e)```.  
```GestureStateChangeEventArgs``` has *State* and *PreviousState* properties.
- If you use **UnityScript**, first, you need to make sure that **Use SendMessage** check box is checked on the gesture. After that you need to declare a method in your script with signature ```OnGestureStateChanged(sender:Gesture):void``` which will be called every time the gesture changes state. To find out the current state use ```sender.State``` property.

But if you are using a specific gesture, for example **TapGesture**, you can use its **Tapped** event which is essentially the same as _Gesture.GestureState.Recognized_ but easier to remember. Or if you are using _UnityScript_ you can listen to **OnTap** message.

Example code:

```csharp
private void OnEnable()
{
    GetComponent<TapGesture>().Tapped += tappedHandler;
}

private void OnDisable()
{
    GetComponent<TapGesture>().Tapped -= tappedHandler;
}

private void tappedHandler(object sender, EventArgs e)
{
}
```

For more info about handling gesture events look at [Tutorials section](Tutorials).

## Gestures bundled with TouchScript
TouchScript includes the following gestures.

**DISCRETE**:

1. [Tap Gesture](https://github.com/TouchScript/TouchScript/blob/master/Source/Assets/TouchScript/Scripts/Gestures/TapGesture.cs) / Events: _Tapped_ / Messages: _OnTap_ / recognizes a single/double/triple tap.
1. [Press Gesture](https://github.com/TouchScript/TouchScript/blob/master/Source/Assets/TouchScript/Scripts/Gestures/PressGesture.cs) / Events: _Pressed_ / Messages: _OnPress_ / recognizes when a user presses an object, i.e. when the first touch lands on it. *Is automatically friendly with any other gesture*.
1. [Release Gesture](https://github.com/TouchScript/TouchScript/blob/master/Source/Assets/TouchScript/Scripts/Gestures/ReleaseGesture.cs) / Events: _Released_ / Messages: _OnRelease_ / recognizes when a user releases an object, i.e. when the last touch is lifted off. *Is automatically friendly with any other gesture*.
1. [LongPress Gesture](https://github.com/TouchScript/TouchScript/blob/master/Source/Assets/TouchScript/Scripts/Gestures/LongPressGesture.cs) / Events: _LongPressed_ / Messages: _OnLongPress_ / recognizes when a user holds touches on an object for a specific time interval.
1. [Flick Gesture](https://github.com/TouchScript/TouchScript/blob/master/Source/Assets/TouchScript/Scripts/Gestures/FlickGesture.cs) / Events: _Flicked_ / Messages: _OnFlick_ / recognizes a flick gesture in any direction.

**CONTINUOUS:**

1. [Transform Gesture](https://github.com/TouchScript/TouchScript/blob/master/Source/Assets/TouchScript/Scripts/Gestures/TransformGesture.cs) / Events: _TransformStarted_, _Transformed_, _TransformCompleted_ / Messages: _OnTransformStart_, _OnTransform_, _OnTransformComplete_ / recognizes a transform gesture i.e. translation, rotation, scaling and their combinations.
1. [Screen Transform Gesture](https://github.com/TouchScript/TouchScript/blob/master/Source/Assets/TouchScript/Scripts/Gestures/ScreenTransformGesture.cs) / Events: _TransformStarted_, _Transformed_, _TransformCompleted_ / Messages: _OnTransformStart_, _OnTransform_, _OnTransformComplete_ / same as Transform Gesture but in screen coordinates.
1. [Pinned Transform Gesture](https://github.com/TouchScript/TouchScript/blob/master/Source/Assets/TouchScript/Scripts/Gestures/PinnedTransformGesture.cs) / Events: _TransformStarted_, _Transformed_, _TransformCompleted_ / Messages: _OnTransformStart_, _OnTransform_, _OnTransformComplete_ / similar to Transform Gesture but if an object was pinned to its center and couldn't move only rotate around pin point and scale.
1. [Meta Gesture](https://github.com/TouchScript/TouchScript/blob/master/Source/Assets/TouchScript/Scripts/Gestures/MetaGesture.cs) / Events: _TouchBegan_, _TouchMoved_, _TouchEnded_, _TouchCancelled_ / Messages: _OnTouchBegan_, _OnTouchMoved_, _OnTouchEnded_, _OnTouchCancelled_ / redispatches all touch events for an object it is attached to as separate events. If you are considering to use *MetaGesture* it's usually better to create a custom gesture instead.
1. [UI Gesture](https://github.com/TouchScript/TouchScript/blob/master/Source/Assets/TouchScript/Scripts/Gestures/UI/UIGesture.cs) / Events: none / Messages: none / if placed on a Unity UI element this gesture broadcasts touches into events UI can recognize to make buttons and other interactive objects work.

_TransformGesture_, _PinnedTransformGesture and _ScreenTransformGesture_ use only the first one or two touch points which is fine for a small mobile device but might look odd on a big touch screen, this is why they all have _Clustered*_ counterparts which combine touch points to clusters and work with the centers of these clusters instead of individual touches. 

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