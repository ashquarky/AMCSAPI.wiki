Welcome to the AMCSAPI wiki!

## What is AMCSAPI?
AMCSAPI (**A**sh's **M**ine**c**raft **S**erver **API**) is a .NET class library for quickly and easily interfacing with Minecraft servers in various different ways. Right now, it only supports sending and receiving chat, but will soon support everything from stat querying to player tracking.

## Download and setup
First, download the latest release from [here](https://github.com/QuarkTheAwesome/AMCSAPI/releases). You should now have two DLL files called AMCSAPI and MinecraftClient. Add a reference to AMCSAPI through your IDE (making sure Copy Local (if available) is set to true), build your app, and copy MinecraftClient.dll into the folder your IDE runs your app from (/bin/Debug in Visual Studio). You're ready to go!  
*Note: If you get errors regarding the system not being able to find "MinecraftClient", you probably didn't put the DLL with the same name in the correct place. If all else fails, you can add a reference through the IDE.*

## Get Coding!
**[AMCSAPI Basics](https://github.com/QuarkTheAwesome/AMCSAPI/wiki/AMCSAPI-Basics)** - Getting a simple chat connection running