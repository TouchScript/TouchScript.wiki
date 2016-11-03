# Hello

**TouchScript** was originally developed for large multi-touch surfaces, but today it can be used on every multi-touch device from an iPhone to a large multi-touch wall. [Read more about how TouchScript development started...](Main-Ideas-Behind-TouchScript)

**TouchScript** is being developed by **Valentin Simonov**.  
If you are using it please consider [contributing to the project](How-to-Contribute).

# Introduction

1. **TouchScript** uses [Inputs Sources](Input-Sources) to get Pointers from a touch device, mouse or data received over network.
1. Passes Pointers through [Layers](Layers) which determine an object in your scene which this pointer "hits".
1. The library determines what [Gesture](Gestures) in Transform hierarchy might be interested in this Pointer and lets the gesture do its work.
1. If a gesture recognizes specific pattern in Pointer events (be it pan, pinch or double tap), it either fires immediately (tap) or continues tracking this pattern (pinch).
1. The first gesture in Transforms hierarchy to recognize a pattern takes exclusive ownership over Pointers used in this gesture (unless specified otherwise).

Such system makes gesture recognition simple and extensible.