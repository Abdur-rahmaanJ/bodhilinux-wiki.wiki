Welcome to the bodhilinux-wiki wiki!


# EFL

A core part of BodhiLinux dev is about EFL, the Elightment Foundation Libraries. [Enlightment](https://www.enlightenment.org/) was started as a window manager by [Carsten Haitzler](https://en.wikipedia.org/wiki/Carsten_Haitzler). In the process, several libraries were developped. This collection of libs is called the [Enlightenment Foundation Libraries](). Here's how it breaks down:

## Unified EFL

The Unified Efl API is split into three main areas: 
- Efl_Core, 
- Efl_Net and 
- Efl_Ui, 
each encompassing the one before so you can include a single reference in your app. For basic offline applications use Efl_Core, for additional network and connectivity use Efl_Net and if you are building a graphical application then use Efl_Ui (the widget toolkit).
```
Component	Description
Efl_Core	Structures and functions for application runtime and object lifecycle including mainloop, I/O and events
Efl_Net	Network access and session management including helpers for HTTP etc
Efl_Ui	Full graphical features including scene graph rendering, 3D and widget toolkit
```
## Stable (module based) API
The stable EFL API components are divided into named modules. Core EFL components include:
```
Component	Description
Evas	Core scene graph and rendering
Eina	Data structures and low level helpers
Edje	UI layout & animation data files for themes
Eet	Data (de)serialization and storage
Ecore	Core loop and system abstractions like X11
Efreet	Freedesktop.org standards handling
Eldbus	D-Bus glue and handling
Embryo	Tiny VM and compiler based on Pawn
Eeze	Device enumeration and access library
Emotion	Video decode wrapping, glue and abstraction
Ethumb	Thumbnailing handler
Ephysics	Physics (bullet) wrapper and Evas glue
EIO	Asynchronous I/O handling
Evas Generic Loaders	Extra image loaders for complex image types
Emotion Generic Players	Extra video decoders (for VLC)
Elementary	Widgets and high level abstractions
```

The EFL libs can be used to develop many apps such as [E-Photo](https://www.enlightenment.org/about-ephoto) or a terminal called [Terminology](https://www.enlightenment.org/about-terminology)and [even an ide](https://phab.enlightenment.org/w/projects/edi/)for example!

## Why EFL?

Tizen explains some of the advantages of EFL [here](https://docs.tizen.org/application/native/guides/ui/efl/)


## Lib and docs

EFL is a C lib [git repo here](https://git.enlightenment.org/core/efl.git/). Version bodhi uses: https://www.enlightenment.org/develop/legacy/api/c/start

## Python binding

A Python binding is available which Bodhi makes use of. [Git repo](https://git.enlightenment.org/bindings/python/python-efl.git/tree/)

Install:

```
sudo apt install python3-efl 
```

Note: for the c code to compile you need libefl-dev in bodhi
(as well as the usual build tools like gcc automake and so on)

Examples: https://git.enlightenment.org/bindings/python/python-efl.git/tree/examples | https://git.enlightenment.org/core/efl.git/tree/src/examples

Bodhi-dev on github: https://github.com/BodhiDev

---

[EFL presentation](https://www.youtube.com/watch?v=C7Gb6_EzFiU)
Install efl on ubuntu-based systems: https://www.enlightenment.org/docs/distros/ubuntu-start.md (install lua-jit dev manually)
Install instructions: https://git.enlightenment.org/bindings/python/python-efl.git/tree/INSTALL

Make sure both efl and python-efl have same version

Install cython

Install python3-dev (or python3.9-dev etc)

Install python-dbus-dev