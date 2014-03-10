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

## How to work with gestures