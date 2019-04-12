> Hint: Actual tutorials at [newtondynamics.com](http://newtondynamics.com/wiki/index.php5?title=Tutorials)

## Official tutorials

The Tutorials for Newton 2.0 are built on a common tutorial framework written in C++ provided with the SDK. The framework utilises OpenGL (which is not required to use newton) and all samples are configured for compilation with Microsoft Visual Studio 6 and Microsoft Visual Studio .NET. A basic understanding of C++, 3D Graphics, and Newtonian Physics are assumed.

Note: you need to download the latest version of Newton and set an environment variable name NEWTON_HOME to point to where the newton engine SDK is in you disk.

A typical environment variable looks like this: `NEWTON_HOME=C:\Newton_200\NewtonSDK\sdk`

The more relevants of these tutorials with some variations to conform to Objective-C, are also available for [[iPhone/iPod Touch|http://www.newtondynamics.com/downloads/iPhoneTutorials.zip]].

This iPhone tutorial is built with old version (2.x) of SDK. Simulator library contains some unused functions but this blocks execution on Simulator. So running in Simulator will fire some error related thread functions. Because there are a lot of changes after the tutorial made, you can't run tutorial even with recent build of Newton. Anyway, you can run the tutorial on Device without any problem. I confirmed this compiled and worked with iOS SDK 4.3 / Xcode4 for Device. Of course, you need iOS developer license to run on Device.
Use this tutorial for only proving execution on iOS and studying how-to guide. [[Related discussion thread|http://newtondynamics.com/forum/viewtopic.php?f=12&t=6327&p=46755#p46755]]

### Series 100: Beginner's package

1. [[Getting Started|Getting started - Tutorial 101]]
2. [[Adding Rigid Bodies|Adding Rigid Bodies - Tutorial 102]]
3. [[Adding Joints|Adding Joints - Tutorial 103]]
4. [[Ray Cast And Convex Cast|Ray Cast And Convex Cast - Tutorial 104]]
5. [[Basic Materials|Basic Materials - Tutorial 105]]
6. [[Mesh Collision|Mesh Collision - Tutorial 106]]
7. [[Height Field Collision|Height Field Collision - Tutorial 107]]

### Series 200: Intermediate package

1. [[Advanced Custom Material System|Advanced Custom Material System - Tutorial 201]]
2. [[Player Controller|Player Controller - Tutorial 202]]
3. [[Ray Cast and Convex Cast vehicle controller|Ray Cast and Convex Cast vehicle controller - Tutorial 203]]

## Unofficial tutorials

### General topics

### Engine integrations

1. [[Irrlicht + Newton 2 + Lua|http://shybovycha.github.io/irrlicht-newton-tutorials/]]
2. [[Irrlicht + Newton 2|http://newtondynamics.com/wiki/index.php5?title=Tutorial_-_Irrlicht_Engine_with_Newton_(triangle_meshes_tutorial)]]
3. [[OgreNewt|http://newtondynamics.com/wiki/index.php5?title=Tutorial_-_Ogre_and_Newton_with_OgreNewt_beginners_guide]]
