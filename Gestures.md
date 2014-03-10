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

## Working with gestures
When you add a **Gesture** to a **GameObject**, next you need to subscribe to its ```StateChanged``` event.

- If you use **C#** you just add an event handler like this: ```gesture.StateChanged += gestureStateChangedHandler;```. Where the handler method must have the following signature: ```void gestureStateChangedHandler(object sender, GestureStateChangeEventArgs e)```. ```GestureStateChangeEventArgs``` has *State* and *PreviousState* properties.
- If you use **UnityScript**, first, you need to make sure that **Use SendMessage** check box is checked on the gesture. After that you need to declare a method in your script with signature ```OnGestureStateChanged(sender:Gesture):void``` which will be called every time the gesture changes state. To find out the current state use ```sender.State``` property.

For more info about handling state changes look at [Tutorials section](Tutorials).

## Making gestures work together
Usually when a gesture recognizes it stops all other gestures on the same GameObject from recognizing. The gesture which starts first gets exclusive rights. It's a good way to make sure that, for example, Pan Gesture stops Tap Gesture from recognizing.

But sometimes you want two or more gestures to work together. Such gestures are called **Friendly** within the library. There are two ways to make gestures friendly:

1. Add one to another one's **Friendly Gestures** list in inspector by dragging and dropping.
2. Call ```gesture1.AddFriendlyGesture(gesture2);```.

It doesn't matter what gesture you added to another one's Friendly Gestures list. If one gesture is friendly with another, the second one will automatically be friendly with the first one.