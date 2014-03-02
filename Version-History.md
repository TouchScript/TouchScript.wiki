Please read [here](Versions) about TouchScript versions and what numbering system is used.

### 4.1
- Fixed a bug with Windows 7 touch in 32-bit apps.
- Added PressGesture/ReleaseGesture.IgnoreChildren flag to listen only to touch events on the object.
- Added TouchLayer.TouchBegan event.
- Fixed compile warnings.

### 4.0
- Added 2D support and example scene.
- Methods which were returning RaycastHit now return TouchHit which combines RaycastHit and new RaycastHit2D.
- Fixed an issue with levels reloading.
- Fixed windows touch input in 64-bit builds.
- Touch point target is now copied from RaycastHit.collider.transform, not from RaycastHit.transform since if a RigidBody is attached to object's parent RaycastHit.transform will contain parent transform not object's transform.
- Now one camera can have several layers attached.
- Updated OSC library used in TUIOInput.

### 3.1
- Updated Scaleform integration to use version 4.2 and Unity 4.3.
- Fixed an issue with non-standard camera viewports.
- Fixed GUI errors in Unity 4.3.

### 3.0
- Switched to Unity 4.2. Starting from this version Unity 3.5 is officially not supported.
- Touch input handling and gesture handling functionality was separated into TouchManager and GestureManager classes. Now it's possible to use raw touch points data without any gesture recognition logic.
- Instead of WillRecognizeWith gestures now store an array of Friendly Gestures which now has a nice visual editor.
- TouchScript.DLL now passes WACK for Windows Store applications.
- Added custom editors for all gestures and managers. Everything looks much better now.
- Added Win8TouchInput which uses new Windows 8 API.
- Updated FlickGesture and added an example for it.
- Fixed an issue with MouseInput leaving stuck touch points (issue #10).
- Fixed FullscreenTarget in Foreground mode when camera collider sometimes wouldn't catch touch points.
- Fixed Transformer2D with objects without parent transform (issue #30).
- Now PreviousPosition for still points is handled correctly.
- Simple Scale and Simple Rotate gestures now correctly only react on the first two fingers.
- Instead of Vector#.zero gestures return InvalidPosition if a position doesn't make sense in this case.
- Simple Pan Gesture now has center at point if it has only one point or between first two points if it has more. To be consistent with SimpleScale and SimpleRotate getures.
- Pan Gesture now has its center point between two clusters if there are more than one point.
- Tap Gesture and Long Press Gesture are now discrete.
- Clusters now return TouchPoint.InvalidPosition instead of throwing an exception if not enough points added.
- Base Gesture now returns centroid of all touch points as ScreenPosition instead of the first point's position.
- Removed FullscreenBackgroundTarget from the library. Use FullScreenTarget instead.
- Removed SimpleLongPressGesture and SimpleFlickGesture.
- Removed SimpleTapGesture, TapGesture now reports its position more accurately.
- Renamed MinPointDistance to MinPointsDistance and made it actually matter in SimpleScale and SimpleRotate gestures.
- Renamed TouchesCount to TouchPointsCount and Touches to TouchPoints on TouchManager.
- Moved Win7TouchInput to separate DLL.
- Rearranged examples.
- Other minor changes and fixes.

### 2.1.0
- Changed several API names to make more sense.
- TapGesture now correctly reports touch position.
- LongPressGesture now correctly handles cluster's movement.
- Renamed Clusters to Cluster and fixed movement calculations for Flick and Tap gestures.
- Divided gestures into simple and cluster-based ones. Simple gestures should be faster to process.
- Added some features to Scaleform integration.
- Touch points projection plane now has its center in collider.bounds.center.
- Fixed the issue (#22) with namespaces and default parameters.

### 2.0.1
- Fixed a crash when application using Win7TouchInput exits.

### 2.0
- Upgraded HitTest mechanics. Now it skips disabled cameras and it's possible to ignore specific layers via - Layer Mask. Added a special example illustrating this.
- Win7TouchInput and MouseInput now detect if they are run on iOS or Android and don't cause any trouble.
- More mac-friendly build process.
- Fixed MetaGesture to work on iOS and added it to examples.
- Made LongPressGesture and TapGesture more continuous.
- Moved TuioInput to separate DLL so it doesn't cause troubles for Unity iOS indie users.
- Refactored gestures and added tips to custom editors.
- Added second touch simulator to MouseInput which is activated with ALT+click.

### 2.0b3
- Major refactoring.
- Added layers system.
- Added custom editors to major components.
- Setting up a scene is now much easier.
- Added good examples and docs.
- Integrated Scaleform.
- Added iOS and Android support.
- Fixed many bugs.

### 1.0
- First release.