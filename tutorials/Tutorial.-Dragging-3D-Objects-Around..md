In this tutorial you will learn how to use *PanGesture* to move 3D objects in transform hierarchy.

## Preparing the scene
**(1)** First, we will need a new scene. Please follow [Preparing the scene](Tutorial.-Tap-Gesture.#wiki-preparing-the-scene) section of the previous tutorial to create necessary TouchScript objects.

But this time the scene should look like this: 3 floating objects with green buttons, *Touch Debugger* and 2 input sources.

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/tutorials/images/Dragging-3D-Objects-Around/1.png)

We are going to make these objects interactive.

**(2)** Now, let's add a *CameraLayer* to our camera. A camera layer is used to "see" which objects in the scene can be touched. If you don't add a layer to your scene, TouchScript will create one for you and put it on main camera.

![](https://raw.github.com/wiki/InteractiveLab/TouchScript/tutorials/images/Dragging-3D-Objects-Around/2.png)

[Read more about layers.](Layers)

## Creating a button
**(3)** Let's create a simple 3D button which reacts on touches. For this purpose we will need three gestures: *PressGesture*, *ReleaseGesture* and *TapGesture*.

