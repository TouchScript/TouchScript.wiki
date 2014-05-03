In this tutorial you will learn how to make gestures work together.

If you read more about [Gestures](https://github.com/InteractiveLab/TouchScript/wiki/Gestures) you will learn that they are just state machines fighting for touch points. Usually when a gesture recognizes it stops all other gestures on the same GameObject from recognizing. The gesture which starts first gets exclusive rights. It's a good way to make sure that, for example, Pan Gesture stops Tap Gesture from recognizing.

But sometimes you want two or more gestures work together. Such gestures are called Friendly within the library. Let's see how to work with friendly gestures.

## Preparing the scene
**(1)** First, we will need a new scene. Create a GameObject and call it **TouchScript**. It doesn't have to be called this way, but it's usually better to give appropriate names to objects to be able to find them later. TouchScript has several optional components, it doesn't matter where in the scene you place them but a good practice is to attach all of them to an object named **TouchScript** (the one we have just created).

***

**(2)** Add a [MouseInput](MouseInput) to test the scene on your PC and a [MobileInput](MobileInput) if you want to test on a mobile device. 

> Note: if you don't add any input, when you run a scene MouseInput or MobileInput will be added automatically.  
But it's a good practice to specify and configure inputs beforehand.

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/tutorials/images/Tap-Gesture/2.png)

***

**(3)** Add *TouchScript/Prefabs/Touch Debugger* prefab to visualize your touches on the screen.

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/tutorials/images/Tap-Gesture/3.png)

Now you can run the scene and click around the screen. You will see debug circles where your touches land.  
*In a new version touch circles may be different.*

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/tutorials/images/Dragging-3D-Objects-Around/5.png)

> Note: you can simulate multitouch input with [mouse](MouseInput) by pressing and holding **ALT** while clicking on the screen.

***

**(4)** Now, let's add a *CameraLayer* to our camera. A camera layer is used to "see" which objects in the scene can be touched. If you don't add a layer to your scene, TouchScript will create one for you and put it on main camera.

[Read more about layers.](Layers)

## Creating the rings
**(5)** Now let's create the following scene setup.

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/tutorials/images/Friendly-Gestures/1.png)

You can see two nested objects called **Ring** and **Ring 2**. Both of them consist of stretched cubes with colliders.

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/tutorials/images/Friendly-Gestures/2.png)

We need colliders so that TouchScript could find out if any of the touches hit anything in the scene.

***

**(6)** Let's add **RotateGesture** and **Transformer2D** to **Ring**. **RotateGesture** interprets finger movements as a rotation and sense appropriate events which **Transformer2D** listens to and applies rotation to the game object.

Make sure that you configure **RotateGesture** like it's shown on the screenshot.

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/tutorials/images/Friendly-Gestures/3.png)

We need *Rotation Threshold* to be set to *0* to start this gesture right when the user rotates an object a bit. This will be relevant later when we add gestures to the pink ring to make this gesture start earlier if only the cyan ring is affected. Also, make sure that you set *Projection Type* to *Local* and *Projection Normal* to *(0, 0, 1)*. This way we are telling the gesture that it must rotate around Z axis in local coordinates.

Press **Play** and try to rotate the cyan ring. You can do this with [MouseInput](MouseInput) second touch simulator which can be activated by pressing and holding ALT key.

***

**(7)** Now let's add **ScaleGesture**. Set its parameters as following:

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/tutorials/images/Friendly-Gestures/4.png)

If you now press **Play** you will see that **ScaleGesture** rarely works (if at all). Try changing **RotateGesture**'s *Rotation Threshold* to something like 3 and you'll see that now **ScaleGesture** works more often. Anyway, if one of them starts another one will never be recognized while the first one is still active.

***

**(8)** Do the same with the outer ring. Make sure that you set all the parameters as on the following image.

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/tutorials/images/Friendly-Gestures/5.png)

## Making gestures friendly
**(9)** To make **RotateGesture** work with **ScaleGesture** simultaneously we need to tell TouchScript that these gestures are friendly. In Unity IDE you can do this just by dragging one gesture to another one's **Friendly Gestures** list.

If you do this you will see that both of them now have each other in their **Friendly Gestures** lists. Do the same with the other ring, press **Play** and try to scale and rotate the objects at the same time.

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/tutorials/images/Friendly-Gestures/6.png)

## Conclusion
Though in TouchScript every gesture tryes to work alone you can make them work together making them **Friendly**.

And this is not the only interesting part of this tutorial. Try to scale and rotate having one touch on the inner ring and another one on the outer ring. You will see that it works just fine because the inner ring is a child of the outer one.

Working in Unity transform hierarchy — this is what makes TouchScript so powerful.