Before upgrading you might want to read:
- [TouchScript version numbers](Versions),
- [Change log](https://github.com/TouchScript/TouchScript/releases).

## Upgrading to 7.0
**TouchScript** version 7.0 works only with Unity 5.1+. Make sure that you have an appropriate version.

Before version 7.0 TouchScript was packaged as a few DLLs and wasn't distributed in source code, since version 7.0 TouchScript is developed in a Unity project and is distributed in source code plus examples. This is a significant change and will break your current projects using TouchScript.

If you are upgrading a project don't forget to back it up. 

Here's the list of breaking changes:

1. All class UIDs are now different, you will have to manually reattach scripts to game objects where they are missing.
1. Lib folder and numerous Unity projects were removed, new folder structure is described [here](How-to-Contribute).
1. TouchManager and GestureManager now send began, moved, ended and cancelled events with individual touches instead of List<ITouch>. Custom gestures and touch handling code will have to be refactored.
1. ITouch interface is removed. All occurrences of "ITouch" should be changed to "TouchPoint".
1. TouchHit is now a struct. ITouchHit, ITouchHit2D and ITouchHit3D were removed. If you have code using this struct please consult [API docs](http://touchscript.github.io/docs/Index.html?topic=html/T_TouchScript_Hit_TouchHit.htm).
1. Layer.ProjectTo was removed, added GetProjectionParams instead. Use ProjectionUtils.Project with layer's projectionParams to project points.
1. MouseInput, MobileInput and Windows(7/8)Inputs were removed. Use StandardInput instead.
1. PanGesture, RotateGesture, ScaleGesture, corresponding Simple* gestures and Transformer2D were removed. Use TransformGesture and Transformer components instead.
1. TouchLayers now add themselves to TouchManager which updates them manually. If you have a custom layer you will need to update it.