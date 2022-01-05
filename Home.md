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

[Compilation instructions](https://github.com/f4exb/sdrangel/wiki/Compile-from-source-in-Linux) are given in a  particular reference context: Ubuntu 21.10 with prerequisites installed. See in the compilation instructions why 21.10 is preferred over 20.04 LTS. It is very unlikely that problems occurring in this context will reach the master branch. However as this is source code I (as the Maintainer) cannot prevent you (as the User or Collaborator) from trying to compile it in a different context. However in this case you must show evidence that something is wrong in the code. Throwing out the compiler output is clearly not sufficient.

<h3>Reporting run time issues</h3>

A SDR application is complex having close interaction with hardware devices most often connected via USB and running in real time. Many things can happen that are related to your environment and the purpose is to extract what is relevant to the software itself. You may also consider an issue what is just a limitation. You must describe the conditions and scenario that leads to what you consider an issue the best possible so it can be reproduced in the Maintainer's reference environment.

<h3>Reference environments</h3>

This corresponds to the reference development environment and environments for which the artifacts are built:
  - Linux Ubuntu 21.10
  - Linux Ubuntu 20.04 
  - Windows 10

<h2>Snap and Flatpak</h2>

You will find `flatpak` and `snap` folders in the source tree. They have been contributed and kept in case someone finds it useful. However Flatpak and Snap are not supported and even not recommended.

<h2>Continuous Integration and Delivery</h2>

For every release on master branch the resulting artifacts are uploaded to the [releases section](https://github.com/f4exb/sdrangel/releases).

<h3>Linux and Docker</h3>

This is done using [Appveyor](https://www.appveyor.com/) and is driven by the [.appveyor.yml](https://github.com/f4exb/sdrangel/blob/master/.appveyor.yml) file. The builds are run at the owner premises.

The Linux build yields a .deb file and is done in a docker container based on a Ubuntu 20.04 image provided by Appveyor. The Qt version in use is 5.12.8.

The Docker image is built using [this Dockerfile](https://github.com/f4exb/sdrangel-docker/blob/master/sdrangel/Dockerfile).

You can check [SDRangel project](https://ci.appveyor.com/project/f4exb/sdrangel) in Appveyor where all builds and artifacts may be consulted.

<h3>Windows</h3>

This is done via the Actions Github feature and based on [this file](https://github.com/f4exb/sdrangel/blob/master/.github/workflows/sdrangel.yml) The build is based on MSVC 2019 and Qt 5.15.2

You can check [this section](https://github.com/f4exb/sdrangel/actions/workflows/sdrangel.yml) for the latest builds.

<h2>Repository branches</h2>

  - master: this is the default branch and is the most up to date that will eventually make the next release. This is the branch used to produce release artifacts.
  - next_release: this branch may appear temporarily when a lot of feature branches need to be merged together before being merged to master for the next release. This avoids polluting the master branch with versions that are not mature enough or may break.
  - feature-nnn: feature branches are current developments related to issue nnn when these developments are made publicly available before being merged to master or next_release
  - v5: this was SDRangel version 5 and used to be the tip of development before merge back to master into v6. It is kept for reference in case something is found missing in the now master branch
