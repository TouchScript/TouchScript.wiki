In this tutorial you will learn how to set up a basic scene using TouchScript and use [Tap Gesture](Gestures) to handle user interaction.

*This example was originally created by [@mholub](https://github.com/mholub).*

## Preparing the scene
**(1)** First of all we need to create a new scene. You will need a plane with a collider, a camera, directional light and a cube with ```BoxCollider``` and ```Rigidbody``` attached to it.

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/tutorials/images/Tap-Gesture/1.png)

**(2)** Create a GameObject and call it **TouchScript**. It doesn't have to be called this way, but it's usually better to give appropriate names to objects to be able to find them later. TouchScript has several optional components, it doesn't matter where in the scene you place them but a good practice is to attach all of them to an object named **TouchScript** (the one we have just created).

**(3)** Add a [MouseInput](MouseInput) to test the scene on your PC and a [MobileInput](MobileInput) if you want to test on a mobile device. 

> Note: if you don't add any input, when you run a scene MouseInput or MobileInput will be added automatically.  
But it's a good practice to specify and configure inputs beforehand.

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/tutorials/images/Tap-Gesture/2.png)

**(4)** Add *TouchScript/Prefabs/Touch Debugger* prefab to visualize your touches on the screen.

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/tutorials/images/Tap-Gesture/3.png)

Now you can run the scene and click around the screen. You will see debug circles where your touches land.

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/tutorials/images/Tap-Gesture/4.png)

> Note: you can simulate multitouch input with [mouse](MouseInput) by pressing and holding **ALT** while clicking on the screen.