A singleton game object to detect taps and swipes on mobile devices.

## Setup
Add an emtpy game object to the scene where you intend to use the Swipe Manager and tweak the values accordingly.

![config](https://github.com/edcasillas/unity-common-utils-wiki-img/blob/main/swipemanager-config.png?raw=true)

* **MaxFingers**: How many fingers should the swipe manager detect.
* **Sensibility**: Can be tweaked for both axes.
* **Smooth Rewind Horizontal/Vertical Time**: Set this value to anything greater than zero to make swipes act like an analog joystick that smoothly returns to zero, instead of jumping from its current value to zero when the swipe ends.

If you don't add a `SwipeManager` Component to any game object, a new game object will be created when it's first used. This class guarantees that `.Instance` will always have a valid value.

