godot-distrho
=============

![godot-distrho](./images/godot_distrho.png)

[![builds](https://github.com/nonameentername/godot-distrho/actions/workflows/builds.yml/badge.svg)](https://github.com/nonameentername/godot-distrho/actions/workflows/builds.yml)
[![docker_builds](https://github.com/nonameentername/godot-distrho/actions/workflows/build_images.yml/badge.svg)](https://github.com/nonameentername/godot-distrho/actions/workflows/build_images.yml)

> [!NOTE]
> **This project has been superseded by [godot-csound-distrho](https://github.com/nonameentername/godot-csound-distrho) and [csound-distrho](https://github.com/nonameentername/csound-distrho).**
> - Use **[godot-csound-distrho](https://github.com/nonameentername/godot-csound-distrho)** to build LV2 and VST3 Csound audio plugins with Godot Web UIs.
> - Use **[csound-distrho](https://github.com/nonameentername/csound-distrho)** if you prefer building plugin UIs with plain HTML/CSS/JavaScript.

Godot GDExtension library to allow building audio plugins in Godot.  Currently works with Godot v4.8 stable release.

## Projects using godot-distrho

* [godot-distrho-example](https://github.com/nonameentername/godot-distrho-example) - A minimal synthesizer audio plugin example.
* [godot-synths](https://github.com/nonameentername/godot-synths) - A collection of synthesizers built with Godot. ([demo](https://nonameentername.github.io/godot-synths/godot-synths.html))

How to Install
--------------
Download latest [release](https://github.com/nonameentername/godot-distrho/releases/latest) and extract into Godot project.

How to Build
------------

This project uses docker to build the project for different platforms.
The build scripts were developed using Ubuntu (x86_64).


## Instructions

1. Install docker using apt:

```bash
sudo apt install docker.io
```

2. Add user to docker group:

```bash
sudo usermod -a -G docker $USER
```

3. Initialize git submodules:

```bash
git submodule update --init --recursive
```

4. Build project using make:

```bash
#build all platforms
make all

#build for ubuntu
make ubuntu

#build for windows
make mingw

#build for MacOS
make osxcross
```
