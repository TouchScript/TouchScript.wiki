In **TouchScript** only gestures can receive touch events. The library comes with several built-in gestures which handle most of the cases, but sometimes it's just easier to write a new one than try to combine them. This knowledge also is useful for better understanding how **TouchScript** works.

[Read more about gestures and gesture types.](Gestures)

This tutorial assumes that the reader knows C#.

## The task
Let's imagine that we are making a game where we have a 3D object which we can shoot in a sense of Angry Birds game, by dragging a ribbon out of it and releasing — the farther we drag the ribbon, the larger the force shooting the object is.

We can approach this task in a couple ways using built-in gestures. For example, have a `PressGesture` on the object which then spawns an invisible dummy with a collider and cancels itself so the dummy would catch the touch. The dummy will have `TranformGesture` and `Transformer` components attached so we could drag it around. The dummy will work as our end of the ribbon. When `TransformGesture` finishes we calculate the distance between the object and the dummy to apply the force.

This approach sounds complicated and is a great candidate for a custom gesture.

## What should this gesture do?
Now we need to think about what the new gesture is supposed to do exactly.

We want it to behave the following way:
1. It should care only about the first active touch.
1. It should be `continuous` and dispatch events when dragged so we could update our logic.
1. When the object is pressed it should fire an event and start.
1. When released it should fire an event.

## Let's get to the code
We will start with the table and a box used in example scenes. This is the box we want to "kick" using the gesture we are going to write. The box must have `BoxCollider` and `RigidBody` components to be able to work with Unity physics.

![](https://raw.github.com/wiki/TouchScript/TouchScript/tutorials/images/Writing-a-Custom-Gesture/start.png)

Next, let's create a C# script, name it `PullGesture` and add this code inside:

```csharp
using UnityEngine;
// Must import this to use Gesture type
using TouchScript.Gestures;

// Let's put our gesture into a namespace so it wouldn't clash with other classes in our project
namespace TouchScript.Tutorial
{
    // The class must inherit from Gesture
    public class PullGesture : Gesture 
    {
    }
}
```

Let's attach this gesture to the Box but it is not doing anything useful right now. To make the gesture "listen" to pointer events we need to add the following code to the class:

```csharp
// Pointers pressed this frame
protected override void pointersPressed(IList<Pointer> pointers)
{
    Debug.Log("Pressed!");
}

// Pointers updated this frame
protected override void pointersUpdated(IList<Pointer> pointers)
{
    Debug.Log("Updated!");
}

// Pointers released this frame
protected override void pointersReleased(IList<Pointer> pointers)
{
    Debug.Log("Released!");
}

// Pointers cancelled this frame
protected override void pointersCancelled(IList<Pointer> pointers)
{
    Debug.Log("Cancelled!");
}
```

At this point your IDE will complain about missing classes, so just add the following usings on top of the file:

```csharp
using System.Collections.Generic;
using TouchScript.Pointers;
```

`pointersPressed`, `pointersUpdated`, `pointersReleased` and `pointersCancelled` methods are called when the gesture receives pointer events, and here is the place where the logic looking for patterns should be implemented. But, first let's  add events other scripts expect from this gesture.

> Note: it is not mandatory to have custom events in a gesture, other scripts can always subscribe to `StateChanged` event and listen to the gesture state changes, but having custom dedicated events is always nicer.

```csharp
public event EventHandler<EventArgs> Pressed
{
    add { pressedInvoker += value; }
    remove { pressedInvoker -= value; }
}

public event EventHandler<EventArgs> Pulled
{
    add { pulledInvoker += value; }
    remove { pulledInvoker -= value; }
}

public event EventHandler<EventArgs> Released
{
    add { releasedInvoker += value; }
    remove { releasedInvoker -= value; }
}

// Needed to overcome iOS AOT limitations
private EventHandler<EventArgs> pressedInvoker, pulledInvoker, releasedInvoker;
```

At this point you will also need to add this using to be able to use `EventHandler` and `EventArgs` classes:

```csharp
using System;
```

## Gesture logic
Now that we have our nice events, let's write the actual logic behind the gesture.

TBC