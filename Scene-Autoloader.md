The **Scene Autoloader** is a tool that allows you to define a starting scene for your game, and start playing from that scene every time you hit the play button on the Unity Editor.

![Scene Autoloader](https://raw.githubusercontent.com/edcasillas/unity-common-utils/master/Runtime/UI/SimpleColorPicker/spectrum_chart.jpg)

This is specially useful when you have one or more scenes loading prerequisites of your game, without which other scenes couldn't run. Your usual workflow would be to edit a scene, then open your initial scene, hit Play, test, then open the scene you were previously editting to continue working.

The **Scene Autoloader** aims to speed up this workflow by defining a starting scene, so you can edit a scene, hit play and start your game right from that "master" scene; when you stop the game, the Editor will take you back to the scene you were previously editting so you can continue working.

To configure the Scene Auto Loader, open the menu "Tools->Configure Scene Autoloader...". Select your master scene and check the _Load this scene on Play_ checkbox (and uncheck if you don't want the master scene to load when you hit Play).

An additional option appears when the _Load this scene on Play_ checkbox is checked: _Auto Save on Play_ allows you to save your current changes automatically without any prompt when you hit the Play button.

Don't forget to press the _Save Changes_ button on this screen when you're finished.