Layers is an important concept in TouchScript.

When touches are created by [Input Sources](Input-Sources) the library needs to find out if these touches actually hit anything in the scene. TouchScript does this using a sorted list of layers, i.e. objects extending [TouchLayer](https://github.com/InteractiveLab/TouchScript/blob/develop/TouchScript/Layers/TouchLayer.cs) class.

A target of a touch is a Transform in the scene.

Every layer from top to bottom is asked whether a new touch hits anything in this layer. If it does, this target is assigned to ```ITouch.Target``` and the loop stops. Layers also get notified of all touch-related events (began, moved, ended, cancelled) and can route this events to other subsystems. This is how [ScaleformLayer](Scaleform) is done.

## Working with layers
Right now TouchScript has the following layers:
- **CameraLayer** which handles 3d objects with 3d colliders,
- **CameraLayer2D** which handles 2d objects with 2d colliders,
- **ScaleformLayer** which reroutes touches to overlay Flash interface.

If when the game starts there are no layers in the scene a *CameraLayer* is created and assigned to ```Camera.main```.

You can create layers manually in the Editor and change their ordering using [TouchManager](TouchManager) component or using ```ITouchManager.ChangeLayerIndex(int at, int to);``` method from your scripts.

## Implementing your own layer
If you want to implement your own layer you can use [CameraLayer](https://github.com/InteractiveLab/TouchScript/blob/develop/TouchScript/Layers/CameraLayer.cs) as example.