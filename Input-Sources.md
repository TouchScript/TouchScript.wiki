In TouchScript all input comes from **Input Sources**, i.e. objects implementing [IInputSource](https://github.com/TouchScript/TouchScript/blob/master/Source/Assets/TouchScript/Scripts/InputSources/IInputSource.cs) interface. After a touch gets into the system TouchScript treats it the same as all the others no matter what input source was used.
  
Right now the library includes the following input sources:
- StandardInput — implements mobile touch input, desktop touch input and mouse input,
- [TUIOInput](TUIOInput) — listens to an UDP socket for TUIO messages from network,
- There used to be other input sources but they all are merged into StandardInput since TouchScript 7.0.

If at the start of a game there're no input sources in the scene, an instance of StandardInput is added.

## Adding a new input source
If you want to route touches from any external source or you have any other idea how to create touches, you should implement a new **Input Source**. This way you can be sure that all other components of TouchScript will work with your touches the same way as they work with all other input sources.

Before implementing your own input source you should check out how some other input source works. For example, [StandardInput](https://github.com/TouchScript/TouchScript/blob/master/Source/Assets/TouchScript/Scripts/InputSources/StandardInput.cs) might be a good example.

If you are extending provided [InputSource](https://github.com/TouchScript/TouchScript/blob/master/Source/Assets/TouchScript/Scripts/InputSources/InputSource.cs) class you just need to call:
- ```TouchPoint beginTouch(Vector2 position, Tags tags)``` when you want to create a touch at ```position``` ([docs](http://touchscript.github.io/docs/Index.html?topic=html/M_TouchScript_InputSources_InputSource_beginTouch.htm)),
- ```void endTouch(int id)``` when you want to remove a touch,
- ```void moveTouch(int id, Vector2 position)``` when you want to update a touch,
- ```void cancelTouch(int id)``` when you want to cancel a touch.

Every Input Source must register itself to ```TouchManager.Instance``` using [AddInput](http://touchscript.github.io/docs/Index.html?topic=html/M_TouchScript_InputSources_InputSource_beginTouch.htm) method. [InputSource](https://github.com/TouchScript/TouchScript/blob/master/Source/Assets/TouchScript/Scripts/InputSources/InputSource.cs) class does it automatically.

If ain input source wants to get updates from TouchManager it must implement [UpdateInput](http://touchscript.github.io/docs/Index.html?topic=html/M_TouchScript_InputSources_IInputSource_UpdateInput.htm) method which is called by TouchManager every frame at the beginning of update cycle in specific order.

Another method which must be implemented by an input source is [CancelTouch](http://touchscript.github.io/docs/Index.html?topic=html/M_TouchScript_InputSources_IInputSource_CancelTouch.htm) which is called by TouchScript when a touch is cancelled internally and if this touch should be returned to the system.
