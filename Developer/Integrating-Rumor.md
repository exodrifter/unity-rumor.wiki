This is the guide for integrating Rumor into a Unity3D project. If you are a writer, see the [Beginner's Guide][] instead.

# Installing Rumor

There are a few different ways to install the Rumor plugin into Unity. This guide covers two options.

## Unity Package

You can install Rumor by downloading the latest `.unitypackage` release from the [releases page](/exodrifter/unity-rumor/release). This is a good choice if you either don't know how or want to avoid using git submodules.

You can then import the package as you would with any other Unity package by going to `Assets > Import Package > Custom Package...`, and then selecting the package you downloaded.

[[/Images/Import.png]]

## Submodules

You can install Rumor by adding the repository as a submodule in your git project. Using submodules is a good choice if you want bleeding edge updates.

Setting up Rumor using submodules will not be covered in this guide, but [Pro Git has an excellent guide][] if you are interested in learning more.

# Rumor Hooks

Rumor works by allowing you to query or ask for updates to [The Stage](/exodrifter/unity-rumor/wiki/The-Stage).

[Beginner's Guide]: /exodrifter/unity-rumor/wiki/Beginners-Guide
[Pro Git has an excellent guide]: https://git-scm.com/book/en/v2/Git-Tools-Submodules
