<h2>Instructions</h2>

Compiling from source can be done by building a Docker image with the [SDRangel in Docker project](https://github.com/f4exb/sdrangel-docker) more specifically the [SDRangel section](https://github.com/f4exb/sdrangel-docker/tree/master/sdrangel). Note that you may also execute the instructions in the Dockerfile manually although building with Docker will do the same automatically.

<h2>Instructions for manual build</h2>

The procedure described here applies to the Linux system and assumes <code>/opt/build</code> is the base for the sources used to build and <code>/opt/installation</code> is the base for the installation directories. It is assumed these directories are owned by your user. Hence assuming the user is <code>user</code> in group <code>users</code> you would do the following to create them (once):

<pre><code>sudo mkdir -p /opt/build
sudo chown user:users /opt/build
sudo mkdir -p /opt/install
sudo chown user:users /opt/install
</code></pre>

You may change these locations at your will like using your home directory for the sources but it is strongly advised **not** to use the system directories for installation (<code>/usr, /usr/local</code>) and thus never have to do <code>sudo make install</code>. This is a bad idea as a principle for application software.

As a general prerequisite you should have the following packages installed:

Debian systems (Debian, Ubuntu, Raspbian, Armbian):

<pre><code>sudo apt-get update && sudo apt-get -y install git cmake g++ pkg-config autoconf automake libtool libfftw3-dev libusb-1.0-0-dev libusb-dev qt5-default qtbase5-dev qtchooser libqt5multimedia5-plugins qtmultimedia5-dev libqt5websockets5-dev qttools5-dev qttools5-dev-tools libqt5opengl5-dev qtbase5-dev libboost-all-dev libasound2-dev pulseaudio libopencv-dev libxml2-dev bison flex ffmpeg libavcodec-dev libavformat-dev libopus-dev</code></pre>

In addition for Raspbian: <code>sudo apt-get install freeglut3-dev</code>

OpenSUSE:

<pre><code>sudo zypper install git cmake fftw3-devel gcc-c++ autoconf automake libtool libusb-1_0-devel libqt5-qtbase-devel libQt5OpenGL-devel libqt5-qtmultimedia-devel libqt5-qttools-devel libQt5Network-devel libqt5-qtwebsockets-devel-32bit libQt5Widgets-devel boost-devel alsa-devel pulseaudio opencv-devel libopus-devel bison flex doxygen dkms python-cheetah</code></pre>

Arch:

<pre><code>sudo pacman -S git cmake gcc pkgconf autoconf automake libtool fftw libusb qt5-base qt5-multimedia 
 qt5-websockets qt5-tools boost boost-libs alsa-lib opus pulseaudio bison flex doxygen dkms python-cheetah</code></pre>

<h2>Non-hardware dependencies</h2>

These are dependencies, and are required to build SDRangel properly. Since not all of these are distributed in upstream packages (or don't have the tested version upstream), it is required that these are also build from source.

<h3>CM265cc</h3>

<pre><code>cd /opt/build
git clone https://github.com/f4exb/cm256cc.git
cd cm256cc
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/cm256cc ..
make -j $(nproc) install
</code></pre>

<h3>MBElib</h3>

<pre><code>cd /opt/build
git clone https://github.com/szechyjs/mbelib.git
cd mbelib
git reset --hard e2d84c1
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/mbelib ..
make -j $(nproc) install
</code></pre>

<h3>SerialDV</h3>

<pre><code>cd /opt/build
git clone https://github.com/f4exb/serialDV.git
cd serialDV
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/serialdv ..
make -j $(nproc) install
</code></pre>

<h3>DSDcc</h3>

<pre><code>cd /opt/build
git clone https://github.com/f4exb/dsdcc.git
cd dsdcc
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/dsdcc -DUSE_MBELIB=ON -DLIBMBE_INCLUDE_DIR=/opt/install/mbelib/include -DLIBMBE_LIBRARY=/opt/install/mbelib/lib/libmbe.so -DLIBSERIALDV_INCLUDE_DIR=/opt/install/serialdv/include/serialdv -DLIBSERIALDV_LIBRARY=/opt/install/serialdv/lib/libserialdv.so ..
make -j $(nproc) install
</code></pre>

<h3>Codec2/FreeDV</h3>

<pre><code>sudo apt-get -y install libspeexdsp-dev libsamplerate0-dev
cd /opt/build
git clone https://github.com/drowe67/codec2.git
cd codec2
git reset --hard 76a20416d715ee06f8b36a9953506876689a3bd2
mkdir build_linux; cd build_linux
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/codec2 ..git cmake g++ pkg-config autoconf automake libtool libfftw3-dev libusb-1.0-0-dev libusb-dev qt5-default qtbase5-dev qtchooser libqt5multimedia5-plugins qtmultimedia5-dev libqt5websockets5-dev qttools5-dev qttools5-dev-tools libqt5opengl5-dev qtbase5-dev libboost-all-dev libasound2-dev pulseaudio libopencv-dev libxml2-dev bison flex ffmpeg libavcodec-dev libavformat-dev libopus-dev
make -j $(nproc) install
</code></pre>

<h2>Hardware dependencies</h2>

You can choose to compile only the plugins corresponding to your hardware. In the final step to build SDRangel specify only the directories that correspond to your hardware. 

For those installations instructions that include something similar to: <code>-DINSTALL_UDEV_RULE=OFF</code> this will not install the [udev](https://wiki.debian.org/udev) rules (since you aren't running as root), but this may cause the hardware not to function if this is the first time you are installing that specific library.

Specific versions of packages listed are the ones developers have tested, and are known to work. If you are a developer, and know that more up to date libraries also work.

<h3>Airspy</h3>

Version 1.0.9; Sep 24, 2016

<pre><code>cd /opt/build
git clone https://github.com/airspy/host.git libairspy
cd libairspy
git reset --hard 5c86e53
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/libairspy ..
make -j4 install
</code></pre>

<h3>SDRplay RSP1</h3>

<pre><code>cd /opt/build
git clone https://github.com/f4exb/libmirisdr-4.git
cd libmirisdr-4
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/libmirisdr ..
make -j4 install
</code></pre>

<h3>RTL-SDR</h3>

Not the official osmocom.org repo, but the official librtlsdr version from Feb 14, 2017

<pre><code>cd /opt/build
git clone https://github.com/librtlsdr/librtlsdr.git
cd librtlsdr
git reset --hard c7d970a
mkdir build; cd build
cmake -Wno-dev -DDETACH_KERNEL_DRIVER=ON -DCMAKE_INSTALL_PREFIX=/opt/install/librtlsdr ..
make -j4 install
</code></pre>

<h3>Pluto SDR</h3>

Version 0.17, Jan 10, 2019

<pre><code>cd /opt/build
git clone https://github.com/analogdevicesinc/libiio.git
cd libiio
git reset --hard 5bdc242
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/libiio -DINSTALL_UDEV_RULE=OFF ..
make -j4 install
</code></pre>

Please note that you will need version 0.29 (or higher) of the firmware.

<h3>BladeRF all versions</h3>

Version 2018.08, Aug 30, 2018

<pre><code>cd /opt/build
git clone https://github.com/Nuand/bladeRF.git
cd bladeRF/host
git reset --hard 32058c4
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/libbladeRF -DINSTALL_UDEV_RULES=OFF ..
make -j4 install
</code></pre>

<h3>HackRF</h3>

Feb 28, 2017

<pre><code>cd /opt/build
git clone https://github.com/mossmann/hackrf.git
cd hackrf/host
git reset --hard 9bbbbbf
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/libhackrf -DINSTALL_UDEV_RULES=OFF ..
make -j4 install
</code></pre>

<h3>LimeSDR</h3>

Release v19.01.0, Feb 8 2019

<pre><code>cd /opt/build
git clone https://github.com/myriadrf/LimeSuite.git
cd LimeSuite
git reset --hard 025ffa1a
mkdir builddir; cd builddir
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/LimeSuite ..
make -j4 install
</code></pre>

<h3>AirspyHF</h3>

Oct 5 2018

<pre><code>cd /opt/build
git clone https://github.com/airspy/airspyhf
cd airspyhf
git reset --hard 075b8f9
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/libairspyhf ..
make -j4 install
</code></pre>

<h3>Perseus</h3>

Apr 21 2019

<pre><code>cd /opt/build
git clone https://github.com/f4exb/libperseus-sdr.git
cd libperseus-sdr
git checkout fixes
git reset --hard afefa23
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/libperseus ..
make
make install
</code></pre>

<h3>XTRX</h3>

<pre><code>cd /opt/build
git clone https://github.com/xtrx-sdr/images.git xtrx-images
cd xtrx-images
git reset --hard 053ec82
git submodule init
git submodule update
cd sources
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/xtrx-images -DENABLE_SOAPY=NO ..
make
make install
</code></pre>

To use XTRX because <code>libxtrx</code> has dependent sub-libraries before starting SDRangel you need to add the library path to <code>LD_LIBRAY_PATH</code> with <code>export LD_LIBRARY_PATH=/opt/install/xtrx-images/lib:$LD_LIBARY_PATH</code>. If you start SDRangel in a shell script you have to add the export before invoking SDRangel.

<h3>Soapy SDR</h3>

SoapySDR is a bit special since it is an interface with the libraries that interface the hardware so there is a kind of double indirection. We will detail an installation that is done completely outside the standard paths as it has been done done until now. Thus we will refrain from the easy but risky <code>sudo make install</code>.

First let's compile the main SoapySDR stuff:

<pre><code>cd /opt/build
git clone https://github.com/pothosware/SoapySDR.git
cd SoapySDR
git reset --hard 5838bc9
mkdir build; cd build
cmake -DCMAKE_INSTALL_PREFIX=/opt/install/SoapySDR ..
make -j4 install
</code></pre>

So far so good but we will need the support libraries that are the pieces (plugins) that make the link between SoapySDR and the libraries that drive the hardware. They have to be compiled one by one separately as you need them. Let's take a simple example for RTL-SDR assuming that librtlsdr has been compiled and installed as described earlier in <code>/opt/install/librtlsdr</code>:

<h4>RTL-SDR</h4>

<pre><code>cd /opt/build
git clone https://github.com/pothosware/SoapyRTLSDR.git
cd SoapyRTLSDR
mkdir build; cd build
cmake -DCMAKE_INSTALL_PREFIX=/opt/install/SoapySDR  -DRTLSDR_INCLUDE_DIR=/opt/install/librtlsdr/include -DRTLSDR_LIBRARY=/opt/install/librtlsdr/lib/librtlsdr.so -DSOAPY_SDR_INCLUDE_DIR=/opt/install/SoapySDR/include -DSOAPY_SDR_LIBRARY=/opt/install/SoapySDR/lib/libSoapySDR.so ..
make -j4 install
</pre></code>

The support libraries are installed in <code>/opt/install/SoapySDR/lib/SoapySDR/modules0.7</code> (for the 0.7 version). 

<h4>HackRF</h4>

<pre><code>cd /opt/build
git clone https://github.com/pothosware/SoapyHackRF.git
cd SoapyHackRF
mkdir build; cd build
cmake -DCMAKE_INSTALL_PREFIX=/opt/install/SoapySDR -DLIBHACKRF_INCLUDE_DIR=/opt/install/libhackrf/include/libhackrf -DLIBHACKRF_LIBRARY=/opt/install/libhackrf/lib/libhackrf.so -DSOAPY_SDR_INCLUDE_DIR=/opt/install/SoapySDR/include -DSOAPY_SDR_LIBRARY=/opt/install/SoapySDR/lib/libSoapySDR.so ..
make -j4 install
</code></pre>

<h4>LimeSDR</h4>

Assuming you already have cloned LimeSuite and build it in the corresponding previous step.

<pre><code>cd /opt/build
cd LimeSuite/builddir
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/LimeSuite -DCMAKE_PREFIX_PATH=/opt/install/SoapySDR ..
make -j4 install
cp /opt/install/LimeSuite/lib/SoapySDR/modules0.7/libLMS7Support.so /opt/install/SoapySDR/lib/SoapySDR/modules0.7
</code></pre>

<h4>Soapy Remote</h4>

<pre><code>sudo apt-get install libavahi-client-dev
cd /opt/build
git clone https://github.com/pothosware/SoapyRemote.git
cd SoapyRemote
git reset --hard 4f5d717
mkdir build; cd build
cmake -DCMAKE_INSTALL_PREFIX=/opt/install/SoapySDR -DSOAPY_SDR_INCLUDE_DIR=/opt/install/SoapySDR/include -DSOAPY_SDR_LIBRARY=/opt/install/SoapySDR/lib/libSoapySDR.so ..
make -j4 install
</code></pre>

<h4>SDRplay case</h4>

SDRplay interface libraries are not provided in source form. You have to download them from https://www.sdrplay.com/downloads/:

  - Click on the Linux x86 tab
  - Select API/HW DRIVER and follow instructions to download

This will download a run file: <code>SDRplay_RSP_API-Linux-2.13.1.run</code>. You have to make it executable and run it as sudo. This will create files in /usr/local/lib: libmirsdrapi-rsp.so  libmirsdrapi-rsp.so.2  libmirsdrapi-rsp.so.2.13 and put the include file in /usr/local/include/

But remember that we don't like to have this stuff in the /usr structure so let's move it to /opt/install and create a structure like this:

<pre><code>/opt/install/libsdrplay
├── include
│   └── mirsdrapi-rsp.h
└── lib
    ├── libmirsdrapi-rsp.so -> libmirsdrapi-rsp.so.2
    ├── libmirsdrapi-rsp.so.2 -> libmirsdrapi-rsp.so.2.13
    └── libmirsdrapi-rsp.so.2.13
</code></pre> 

So do the following assuming your user is <code>user</code> and group <code>users</code>:

<pre><code>mkdir -p /opt/install/libsdrplay/include
mkdir /opt/install/libsdrplay/lib
cd /usr/local/include
sudo mv mirsdrapi-rsp.h /opt/install/libsdrplay/include
cd ../lib
sudo mv libmirsdrapi-rsp.so.2.13 /opt/install/libsdrplay/lib
sudo rm libmirsdrapi-rsp.so*
sudo chown -R user:users /opt/install/libsdrplay/include
sudo chown -R user:users /opt/install/libsdrplay/lib
cd /opt/install/libsdrplay/lib
ln -s libmirsdrapi-rsp.so.2.13 libmirsdrapi-rsp.so.2
ln -s libmirsdrapi-rsp.so.2 libmirsdrapi-rsp.so
</code></pre>

Then clone, build and install the support library like this:

<pre><code>cd /opt/build
git clone https://github.com/pothosware/SoapySDRPlay.git or
git clone /shared/softs/SoapySDRPlay
cd SoapySDRPlay
mkdir build; cd build
cmake -DCMAKE_INSTALL_PREFIX=/opt/install/SoapySDR -DLIBSDRPLAY_INCLUDE_DIRS=/opt/install/libsdrplay/include -DLIBSDRPLAY_LIBRARIES=/opt/install/libsdrplay/lib/libmirsdrapi-rsp.so -DSOAPY_SDR_INCLUDE_DIR=/opt/install/SoapySDR/include -DSOAPY_SDR_LIBRARY=/opt/install/SoapySDR/lib/libSoapySDR.so ..
make -j4 install
</code></pre>

Before starting any program that uses it (thus SDRangel) you will have to add <code>/opt/install/libsdrplay/lib</code> to the <code>LD_LIBRARY_PATH</code> system variable with <code>export LD_LIBRARY_PATH=/opt/install/libsdrplay/lib:$LD_LIBARY_PATH</code>

<h3>Build SDRangel</h3>

  - This is for a 24 bit samples build. For 16 bit use <code>-DRX_SAMPLE_24BIT=OFF</code>

Additional options on cmake line for partial compilation:
  - <code>-DBUILD_SERVER=OFF</code> to compile the GUI variant only
  - <code>-DBUILD_GUI=OFF</code> to compile the server variant only

Commands are:

<pre><code>cd /opt/build
git clone https://github.com/f4exb/sdrangel.git
cd sdrangel
mkdir build; cd build
cmake -Wno-dev -DDEBUG_OUTPUT=ON -DRX_SAMPLE_24BIT=ON \
-DMIRISDR_DIR=/opt/install/libmirisdr \
-DAIRSPY_DIR=/opt/install/libairspy \
-DAIRSPYHF_DIR=/opt/install/libairspyhf \
-DBLADERF_DIR=/opt/install/libbladeRF \
-DHACKRF_DIR=/opt/install/libhackrf \
-DRTLSDR_DIR=/opt/install/librtlsdr \
-DLIMESUITE_DIR=/opt/install/LimeSuite \
-DIIO_DIR=/opt/install/libiio \
-DPERSEUS_DIR=/opt/install/libperseus \
-DXTRX_DIR=/opt/install/xtrx-images \
-DSOAPYSDR_DIR=/opt/install/SoapySDR \
-DCM256CC_DIR=/opt/install/cm256cc \
-DDSDCC_DIR=/opt/install/dsdcc \
-DSERIALDV_DIR=/opt/install/serialdv \
-DMBE_DIR=/opt/install/mbelib \
-DCODEC2_DIR=/opt/install/codec2 \
-DCMAKE_INSTALL_PREFIX=/opt/install/sdrangel ..
make -j4 install
</code></pre>

<h2>Developer Docs</h2>

There is always a balance between spending time working on developer documentation and a focus on getting functional software. SDRAngel developers (like most developers) give working software a higher priority than comprehensive documentation. End user documentation is found on this wiki. Developer documentation is created on your machine. To do this, ensure that these additional packages are installed before the additional <code>cmake</code> step above.

<pre><code>sudo apt-get update && sudo apt-get -y install doxygen graphviz </code></pre>

then during the cmake, you should see an additional message:
<code><pre>-- added optional 'make dev_docs' for developer documentation generation</code></pre>

now you have an additional make target, <code>make dev_docs</code>; which will take 5-10 minutes and build up developer docs; to allow you better understand the SDRangel codebase. From here you can examine classes, files, and source.

For those interested in adding new devices, start with (search for):
  - <code>DeviceSampleSink</code>  & <code>DeviceSampleSource</code> classes

For those interested in adding new modulators or demodulators, start with (search for):
  - <code>BasebandSampleSink</code> and <code>BasebandSampleSource</code> classes

For those interested in helping with additional documentation, check out the <code>dox.warn</code> file in the build directory for various symbols, parameters and arguments, which need documentation. This would be a good way for anyone to get familiar with the code base before actually contributing code changes.

<h3>Run SDRangel</h3>

For the GUI variant in a terminal do <code>/opt/install/sdrangel/bin/sdrangel</code>

For the server variant check the Wiki pages "SDRangel server with supervisor ..." corresponding to your Linux distribution. These docs will end up in your build directory, and can be viewed with your favorite browser:
<code><pre>firefox ./dev_docs/index.html</code></pre>
