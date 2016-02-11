TouchScript supports devices which send touch data using [TUIO](http://www.tuio.org/) protocol.

To get TUIO data use [TUIOInput](http://touchscript.github.io/docs/Index.html?topic=html/T_TouchScript_InputSources_TuioInput.htm) in your application.  
Be advised that TUIOInput doesn't work on platforms which don't support Sockets (WebGL).

If you want to debug TUIO issues you can record OSC data from your device using [oscreplayer](https://github.com/markcerqueira/oscreplayer) and replay it in Unity editor.