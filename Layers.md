Layers is an important concept in TouchScript.

When touches are created by [Input Sources](Input-Sources) the library needs to find out if these touches actually hit anything in the scene. TouchScript does this using a sorted list of layers, i.e. objects extending [TouchLayer](http://touchscript.github.io/docs/Index.html?topic=html/T_TouchScript_Layers_TouchLayer.htm) class.

A target of a touch is a Transform in the scene.

Every layer from top to bottom is asked whether a new touch hits anything in this layer. If it does, this target is assigned to ```TouchPoint.Target``` and the loop stops. Layers also get notified of all touch-related events (began, moved, ended, cancelled) and can route this events to other subsystems. This is how [ScaleformLayer](Scaleform) is done.

## Working with layers
Right now TouchScript has the following layers:
- [CameraLayer](http://touchscript.github.io/docs/Index.html?topic=html/T_TouchScript_Layers_CameraLayer.htm) which handles 3d objects with 3d colliders,
- [CameraLayer2D](http://touchscript.github.io/docs/Index.html?topic=html/T_TouchScript_Layers_CameraLayer2D.htm) which handles 2d objects with 2d colliders,
- [FullscreenLayer](http://touchscript.github.io/docs/Index.html?topic=html/T_TouchScript_Layers_FullscreenLayer.htm) which attaches to a camera and represents a fullscreen plane parallel to camera's display plane,
- [UILayer](http://touchscript.github.io/docs/Index.html?topic=html/T_TouchScript_Layers_UILayer.htm) which handles UI objects with Graphics components.

You can create layers manually in the Editor and change their ordering using [TouchManager](TouchManager) component or using [ITouchManager.ChangeLayerIndex(int at, int to)](http://touchscript.github.io/docs/Index.html?topic=html/M_TouchScript_ITouchManager_ChangeLayerIndex.htm) method from your scripts.

## Order and instantiation logic
Sometimes it's important to understand how layers you create manually or from a script register themselves with the system. When a scene starts events happen in this order:
- (OnEnable) Everything defined (and manually sorted) on TouchManager component is registered in correct order.
- (EndOfFrame) All layers try to register themselves. Nothing happens if they were already registered in appropriate order by TouchManager. Order here is undefined.
- (NextFrame) If after this there are no layers in the scene, a *CameraLayer* is created and assigned to ```Camera.main```.

## Implementing your own layer
If you want to implement your own layer you can use [CameraLayer](https://github.com/TouchScript/TouchScript/blob/master/Source/Assets/TouchScript/Scripts/Layers/CameraLayer.cs) as example.