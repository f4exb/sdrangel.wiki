<h1>Introduction</h1>
The procedure descibed here applies to the Linux system and assumes <code>/opt/build</code> is the base for the sources used to build and <code>/opt/installation</code> is the base for the installation directories. You may change these locations at your will like using your home directory for the sources but it is strongly advised not to use the system directories for installation (<code>/usr, /usr/local</code>).

As a general prerequisite you should have the following packages installed:

Debian systems (Debian, Ubuntu, Raspbian, Armbian):

<pre><code>sudo apt-get install git cmake g++ pkg-config libfftw3-dev libusb-1.0-0-dev libusb-dev qt5-default qtbase5-dev qtchooser libqt5multimedia5-plugins qtmultimedia5-dev qttools5-dev qttools5-dev-tools libqt5opengl5-dev qtbase5-dev libboost-all-dev libasound2-dev pulseaudio libopencv-dev libsqlite3-dev libxml2-dev bison flex ffmpeg libavcodec-dev libavformat-dev</code></pre>

In addition for Raspbian: <code>sudo apt-get install freeglut3-dev</code>

OpenSUSE:

<pre><code>sudo zypper install git cmake fftw3-devel gcc-c++ libusb-1_0-devel libqt5-qtbase-devel libQt5OpenGL-devel libqt5-qtmultimedia-devel libqt5-qttools-devel libQt5Network-devel libQt5Widgets-devel boost-devel alsa-devel pulseaudio opencv-devel bison flex</code></pre>

Arch:

<pre><code>sudo pacman -S git cmake gcc pkgconf fftw libusb qt5-base qt5-multimedia qt5-tools boost boost-libs alsa-lib pulseaudio bison flex</code></pre>

