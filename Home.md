(work in progress...)

<h2>Mission and expectations</h2>

This software project is committed to Open Source that is you as a visitor, collaborator, simple user... will always be guaranteed access to the source code. You may fork this repository, change the code, take bits to use in another project or just run it. It is important to realize that source code is THE value of this software. Artifacts are considered as accessory. This is NOT free software as in free lunch and when you run it a collaborative attitude is expected.

This software is provided in the hope it will be useful. Its main goal is to provide a Software Defined Radio platform that is committed to:
  - be efficient: code should be written to be conservative on CPU resources it is not because the CPU power of machines constantly increase that this power should be wasted
  - have fast paced instrumental graphics. Thanks to OpenGL spectrum, signal graphics and images can be rendered responsively
  - give power to the user by letting him/her control all aspects of the DSP processing chain. But as you know with greater power comes greater responsibility therefore it is expected that you already have some experience with SDR applications and digital signal processing in general
  - be an experimental platform for amateur radio or anyone interested in matters related to electromagnetism or communication based on electromagnetic waves. It is in no way intended for production moreover mission critical usage. 

<h2>Guidelines to report issues</h2>

As the principal author, owner and maintainer of this software I spend a good part of my free time working on this software, and I do it (mostly) for fun and learning new things. The principal contributors have the same motivation I think. One thing that I can tell you is no fun, is losing time hunting bugs that I cannot reproduce. I have more fun in developing new things, improving existing things or fixing defective things I can fix. And fun is the fuel to keep this project going.

Therefore I ask you (as a User or Collaborator) to take the role of first level support. It means you have to help me and not the opposite: you have to help me understand the problem or what you think is a problem. Hence I would like to enforce the following guidelines.

<h3>Reporting compilation issues</h3>

[Compilation instructions](https://github.com/f4exb/sdrangel/wiki/Compile-from-source-in-Linux) are given in a  particular reference context: Ubuntu 22.04 with prerequisites installed. It is very unlikely that problems occurring in this context will reach the master branch. However as this is source code I (as the Maintainer) cannot prevent you (as the User or Collaborator) from trying to compile it in a different context. However in this case you must show evidence that something is wrong in the code. Throwing out the compiler output is clearly not sufficient.

<h3>Reporting run time issues</h3>

A SDR application is complex having close interaction with hardware devices most often connected via USB and running in real time. Many things can happen that are related to your environment and the purpose is to extract what is relevant to the software itself. You may also consider an issue what is just a limitation. You must describe the conditions and scenario that leads to what you consider an issue the best possible so it can be reproduced in the Maintainer's reference environment.

<h3>Reference environments</h3>

This corresponds to the reference development environment and environments for which the artifacts are built:
  - Linux Ubuntu 24.04
  - Windows 11

<h2>Continuous Integration</h2>

<h3>Linux and Docker</h3>

This is done via Github Actions based on [this file](https://github.com/f4exb/sdrangel/blob/master/.github/workflows/linux.yml) and [Appveyor](https://www.appveyor.com/) driven by the [.appveyor.yml](https://github.com/f4exb/sdrangel/blob/master/.appveyor.yml) file. The Appveyor builds are run at the owner premises.

The Docker image is built using [this Dockerfile](https://github.com/f4exb/sdrangel-docker/blob/master/sdrangel/Dockerfile).

You can check [SDRangel project](https://ci.appveyor.com/project/f4exb/sdrangel) in Appveyor.

<h3>Windows</h3>

This is done via the Github Actions feature and based on [this file](https://github.com/f4exb/sdrangel/blob/master/.github/workflows/sdrangel.yml) The build is based on MSVC 2022 and Qt 6.7.3

Free code signing provided by [SignPath.io](https://about.signpath.io/), certificate by [SignPath Foundation](https://signpath.org/). 

<h3>Mac</h3>

A Github Action is used to build x64 and arm64 dmgs for each release.

<h3>Snap</h3>

A Github Action is used to build an amd64 snap for each release. This is automatically uploaded to the [Snap Store](https://snapcraft.io/sdrangel) on the stable branch.

<h3>Flatpak</h3>

Flatpaks are built by [Flathub](https://flathub.org/apps/org.sdrangel.SDRangel) for each release. Flatpak specific issues can be reported [here](https://github.com/flathub/org.sdrangel.SDRangel)

<h2>Repository branches</h2>

  - master: this is the default branch and is the most up to date that will eventually make the next release.
  - next_release: this branch may appear temporarily when a lot of feature branches need to be merged together before being merged to master for the next release. This avoids polluting the master branch with versions that are not mature enough or may break.
  - feature-nnn: feature branches are current developments related to issue nnn when these developments are made publicly available before being merged to master or next_release
