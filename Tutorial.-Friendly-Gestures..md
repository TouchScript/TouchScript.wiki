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

**(4)** Now let's create the following scene setup.

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/tutorials/images/Friendly-Gestures/1.png)