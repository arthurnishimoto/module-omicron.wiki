# Omicron-Unity Submodule

The Omicron-Unity module is a Unity package designed to aid in the development Unity applications for the CAVE2(TM) Hybrid-Reality environment developed by the Electronic Visualization Laboratory (EVL) at the University of Illinois at Chicago (UIC).

[Omicron SDK](https://github.com/uic-evl/omicron) is a C++ library used to provide a variety of input devices to immersive applications. This module primarily uses Omicron to receive Mocap and Controller information from the CAVE2 tracking system. More experimental components also use multi-touch, or Kinect information (Skeleton tracking and Voice Recognition).

Module-Omicron is designed to be added as a submodule to an existing Unity project using a Git repository. For a fully packaged Unity project, see https://github.com/arthurnishimoto/omicron-unity.

## Components

This module provides examples and tools for aiding the developing Unity applications for CAVE2. Many of the tools are geared toward simulating the user tracked capabilities of the CAVE2 system in order to minimize the need to test basic interaction functionality directly on CAVE2. The major components of this module are:

* OmicronManager - Connects to the Omicron input server to provide access to various input devices
* CAVE2Manager - Manages input events and provides 'CAVE2 Simulator Mode' tools for offline development
* OmicronPlayerController - PlayerController designed to take advantage of the user-tracked virtual environment

### Omicron Manager

OmicronManager serves as a lightweight wrapper for the Omicron library. It handles socket communication with an Omicron oinputserver and processes the events for use by CAVE2Manager within Unity.

### CAVE2 Manager

CAVE2 Manager handles the bulk of processing incoming Omicron events for use in Unity. It also provides a number of options to simulate head and wand tracking and emulate CAVE2 controller inputs using Unity's Input manager.

For example, the WASD keys can be configured to translate the player/CAVE2 as would be expected for a typical Player Controller, but also can be used to only mode the head or wand to emulate a tracked user moving within CAVE2. The IJKL keys can similarly be configured (CAVE2, Head, or Wand).

### Omicron Player Controller

The Omicron Player Controller, through the inputs provided by CAVE2 Manager, is designed to provide programmers with a Player Controller which should behave the same on a development laptop and on CAVE2. The controller provides three modes of interaction (NavModes), similar to what is already used in CAVE2:

* Walk - First-person character controller using gravity and collides with the environment
* Drive - Fly around the environment without gravity or collisions, but without rotational movement. Similar to default [Omegalib](https://github.com/uic-evl/omegalib) navigation.
* Freefly - Same as drive except pitch, yaw, and roll is enabled. Same as Freefly mode in Omegalib or the [Mars](https://www.evl.uic.edu/entry.php?id=2034) or [Constellations](https://www.evl.uic.edu/entry.php?id=2033) CAVE2 demos.

In addition to these NavModes, the Forward Reference of the Player Controller can be specifed:

* CAVE - The forward direction is based on the front of the CAVE2 displays.
* Head - Uses the direction the primary head-tracked user is facing as the forward direction.
* Wand- Uses the direction the primary wand is facing as the forward direction.

Unlike other player controllers, the Omicron Player Controller's collider is based on the position of the tracked user's position in the CAVE2 environment rather than the center of CAVE2.

## Using the Omicron-Unity Module

Unity applications in CAVE2 uses the [getReal3D for Unity](http://www.mechdyne.com/software.aspx?name=getReal3D+for+Unity) plugin by Mechdyne Corporation. This module has a number of #if USING_GETREAL3D defines and #else alternatives. This allows the Omicron-Unity module to be used to develop CAVE2 applications without needing the getReal3D plugin or a Unity 4 professional license until testing on CAVE2.

Before deployment on CAVE2, the USING_GETREAL3D compiler flags must be enabled. This is done by going to File/Build Settings/Player Settings/PC, Mac & Linux Standalone/Other Settings/Configuration/Scripting Define Symbols.

Add `USING_GETREAL3D` to the text field.

Details on this process can be found in the Unity Manual on [Platform Dependent Compilation](http://docs.unity3d.com/Manual/PlatformDependentCompilation.html) under Platform Custom Defines.

### Inputs

[Customizing inputs here]

### Example Scripts

[Stuff goes here]

#### Wand Pointer / Grabber

[The stuff where stuff goes here]

#### Kinect Manager

##### Skeleton Tracking

##### Speech Recognition

***

CAVE2 is a trademark of the University of Illinois Board of Trustees