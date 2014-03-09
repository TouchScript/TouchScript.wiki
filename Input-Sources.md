In TouchScript all input comes from **Input Sources**, i.e. objects implementing [IInputSource](https://github.com/InteractiveLab/TouchScript/blob/develop/TouchScript/InputSources/IInputSource.cs) interface.  
Right now the library includes the following input sources:

- [MouseInput](MouseInput) — converts mouse clicks into touches,
- [MobileInput](MobileInput) — encapsulates Input.Touches Unity API,
- [TUIOInput](TUIOInput) — listens to an UDP socket for TUIO messages from network,
- [Win7TouchInput](Windows-Inputs) and [Win8TouchInput](Windows-Inputs) — implement Windows native touch support.