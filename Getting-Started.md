# Hello

**TouchScript** was originally developed for large multi-touch surfaces, but today it can be used on every multi-touch device from an iPhone to a large multi-touch wall. [Read more about how TouchScript development started...](Main-Ideas-Behind-TouchScript)

**TouchScript** is being developed by **Valentin Simonov**.  
If you are using it please consider [contributing to the project](How-to-Contribute).

# What is this library for?

**TouchScript** can be used in any Unity application where touch input and gestures are needed.

Most common use cases include:
* Unified support of pointer interaction for cross-platform projects or just if you make apps for different platforms.
* Easy to use multi-touch gestures. Just add a gesture to the object you want it to control.
* Automatic gesture recognition in a Transform hierarchy. Imagine that you want a window which can be scaled and a button on it; what if I put one finger on the button, another one outside and try to zoom the window, should the window react on this gesture?

Please take a look at [the examples](https://github.com/TouchScript/TouchScript/tree/master/Source/Assets/TouchScript/Examples) bundled with [the library](https://github.com/TouchScript/TouchScript/releases).

# How to install it

To use **TouchScript** in your project you either need to 
* download the [latest release from Github](https://github.com/TouchScript/TouchScript/releases),
* or get it from [Asset Store](https://www.assetstore.unity3d.com/en/#!/content/7394),
* or clone the [repository](https://github.com/TouchScript/TouchScript) and use the source ([more info on how to do it](https://github.com/TouchScript/TouchScript/wiki/How-to-Contribute)).

# Need help?
 - [FAQ](FAQ)  
_Some of the questions have been already asked multiple times. Check if yours is in the list._
 - [Documentation](http://touchscript.github.io/docs/)  
_Complete up-to-date generated docs with all public API annotated._
 - [Official Forum](http://touchprefab.com/index.php)  
_Want to ask a question about TouchScript? Use the official Forum._
 - [Issues](https://github.com/TouchScript/TouchScript/issues)  
_Found a bug? Got a feature request? Feel free to post it in Issues._ 

# How it works

### TL; DR

1. **TouchScript** uses [Inputs Sources](Input-Sources) to get Pointers from a touch device, mouse or data received over network.
1. Passes Pointers through [Layers](Layers) which determine an object in your scene which this pointer "hits".
1. The library determines what [Gesture](Gestures) in Transform hierarchy might be interested in this Pointer and lets the gesture do its work.
1. If a gesture recognizes specific pattern in Pointer events (be it pan, pinch or double tap), it either fires immediately (tap) or continues tracking this pattern (pinch).
1. The first gesture in Transforms hierarchy to recognize a pattern takes exclusive ownership over Pointers used in this gesture (unless specified otherwise).

Such system makes gesture recognition simple and extensible.

### More info

todo