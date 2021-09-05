# **Xerxes_Engine Log**

## **Initialization**
Xerxes_Engine.Log initializes with the following options:
* Log_Verbosity - [-1 Verbose, 0 Info, 2, Strict, 3 Critical]
* Throw_On_Error - When an error is written to the log, if this is set to true, a Xerxes_Engine_Exception is thrown.
* Throw_On_Warning - Same as Throw_On_Error, but when warnings are written to the log.
* Out - A TextWritter that will receive input from Xerxes_Engine.Log.

## **Usage**
Internal messages only originate from:
* Game
* Game Systems
* Scenes
* Scene Layers
* Game Objects
* Game Object Components

It is recommended that external calls into Log follow the same example. The benefit of following this example is to make for more legible console output.