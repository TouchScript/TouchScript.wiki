In TouchScript all Pointers are created by Input Sources, they:
- Create pointers,
- Correctly set positions and other data for these pointers,
- Recycle pointers when needed.

If you have a real or virtual device which sends pointer data in a format TouchScript doesn't understand, the most correct way to use this data is to create a special Input Source which translates data from that device into TouchScript Pointers. This tutorial describes how to do just that.

## Polling or event model

Before writing a custom Input Source you need to know how device you are working with sends data and what API (if any) it has. There are two models:
1. The device sends data to you as some kind of C# events.
2. You have to ask it every frame if there is new data.

In the first case you'd just subscribe to these events and handle them accordingly. In the second case you need to poll the device manually in `UpdateInput()` method which gets called by TouchScript before updating pointers.