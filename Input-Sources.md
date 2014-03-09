In TouchScript all input comes from **Input Sources**, i.e. objects implementing [IInputSource](https://github.com/InteractiveLab/TouchScript/blob/develop/TouchScript/InputSources/IInputSource.cs) interface. After a touch gets into the system TouchScript treats it the same as all the others no matter what input source was used.
  
Right now the library includes the following input sources:
- [MouseInput](MouseInput) — converts mouse clicks into touches,
- [MobileInput](MobileInput) — encapsulates Input.Touches Unity API,
- [TUIOInput](TUIOInput) — listens to an UDP socket for TUIO messages from network,
- [Win7TouchInput](Windows-Inputs) and [Win8TouchInput](Windows-Inputs) — implement Windows native touch support.

If at the start of a game there're no input sources in the scene, [MouseInput](MouseInput) is created for desktop platforms and [MobileInput](MobileInput) for mobile platforms.

## Adding an new input source
If you want to route touches from any external source or you have any other idea how to create touches, you should implement a new **Input Source**. This way you can be sure that all other components of TouchScript will work with your touches the same way as they work with all other input sources.

Before implementing your own input source you should check out how some other input source works. For example, [MouseInput](https://github.com/InteractiveLab/TouchScript/blob/develop/TouchScript/InputSources/MouseInput.cs) might be a good example.

If you are extending provided [InputSource](https://github.com/InteractiveLab/TouchScript/blob/develop/TouchScript/InputSources/InputSource.cs) class you just need to call:
- ```int beginTouch(Vector2 position)``` when you want to create a touch at ```position```,
- ```void endTouch(int id)``` when you want to remove a touch,
- ```void moveTouch(int id, Vector2 position)``` when you want to update a touch,
- ```void cancelTouch(int id)``` when you want to cancel a touch.

These methods internally call [ITouchMananger](https://github.com/InteractiveLab/TouchScript/blob/develop/TouchScript/ITouchManager.cs)'s BeginTouch, MoveTouch, EndTouch and CancelTouch. So you can also use them.