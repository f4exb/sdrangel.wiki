# Important notice

It is now recommended to execute the whole process by building a Docker image with the [SDRangel in Docker project](https://github.com/f4exb/sdrangel-docker) more specifically the [SDRangel section](https://github.com/f4exb/sdrangel-docker/tree/master/sdrangel). The instructions for building manually found here may not be 100% accurate as the reference is now the [Dockerfile](https://github.com/f4exb/sdrangel-docker/blob/master/sdrangel/Dockerfile). Note that you may also execute the instructions in the Dockerfile manually although building with Docker will do the same automatically.

<h1>Introduction</h1>

The procedure descibed here applies to the Linux system and assumes <code>/opt/build</code> is the base for the sources used to build and <code>/opt/installation</code> is the base for the installation directories. It is assumed these directories are owned by your user. Hence assuming the user is <code>user</code> in group <code>users</code> you would do the following to create them (once):

<pre><code>sudo mkdir -p /opt/build
sudo chown user:users /opt/build
sudo mkdir -p /opt/install
sudo chown user:users /opt/install
</code></pre>

You may change these locations at your will like using your home directory for the sources but it is strongly advised not to use the system directories for installation (<code>/usr, /usr/local</code>) and thus never have to do <code>sudo make install</code>. This is a bad idea as a principle for application software.

As a general prerequisite you should have the following packages installed:

Debian systems (Debian, Ubuntu, Raspbian, Armbian):

<pre><code>sudo apt-get update && sudo apt-get -y install git cmake g++ pkg-config autoconf automake libtool libfftw3-dev libusb-1.0-0-dev libusb-dev qt5-default qtbase5-dev qtchooser libqt5multimedia5-plugins qtmultimedia5-dev libqt5websockets5-dev qttools5-dev qttools5-dev-tools libqt5opengl5-dev qtbase5-dev libboost-all-dev libasound2-dev pulseaudio libopencv-dev libxml2-dev bison flex ffmpeg libavcodec-dev libavformat-dev libopus-dev</code></pre>

In addition for Raspbian: <code>sudo apt-get install freeglut3-dev</code>

OpenSUSE:

<pre><code>sudo zypper install git cmake fftw3-devel gcc-c++ autoconf automake libtool libusb-1_0-devel libqt5-qtbase-devel libQt5OpenGL-devel libqt5-qtmultimedia-devel libqt5-qttools-devel libQt5Network-devel libqt5-qtwebsockets-devel-32bit libQt5Widgets-devel boost-devel alsa-devel pulseaudio opencv-devel libopus-devel bison flex doxygen dkms python-cheetah</code></pre>

Arch:

<pre><code>sudo pacman -S git cmake gcc pkgconf autoconf automake libtool fftw libusb qt5-base qt5-multimedia 
 qt5-websockets qt5-tools boost boost-libs alsa-lib opus pulseaudio bison flex doxygen dkms python-cheetah</code></pre>

<h1>Non-hardware dependencies</h1>

<h2>CM265cc</h2>

<pre><code>cd /opt/build
git clone https://github.com/f4exb/cm256cc.git
cd cm256cc
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/cm256cc ..
make -j4 install
</code></pre>

<h2>MBElib</h2>

<pre><code>cd /opt/build
git clone https://github.com/szechyjs/mbelib.git
cd mbelib
git reset --hard e2d84c1
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/mbelib ..
make -j4 install
</code></pre>

<h2>SerialDV</h2>

<pre><code>cd /opt/build
git clone https://github.com/f4exb/serialDV.git
cd serialDV
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/serialdv ..
make -j4 install
</code></pre>

<h2>DSDcc</h2>

<pre><code>cd /opt/build
git clone https://github.com/f4exb/dsdcc.git
cd dsdcc
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/dsdcc -DUSE_MBELIB=ON -DLIBMBE_INCLUDE_DIR=/opt/install/mbelib/include -DLIBMBE_LIBRARY=/opt/install/mbelib/lib/libmbe.so -DLIBSERIALDV_INCLUDE_DIR=/opt/install/serialdv/include/serialdv -DLIBSERIALDV_LIBRARY=/opt/install/serialdv/lib/libserialdv.so ..
make -j4 install
</code></pre>

<h2>Codec2/FreeDV</h2>

<pre><code>sudo apt-get -y install libspeexdsp-dev libsamplerate0-dev
cd /opt/build
git clone https://github.com/drowe67/codec2.git
cd codec2
git reset --hard 76a20416d715ee06f8b36a9953506876689a3bd2
mkdir build_linux; cd build_linux
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/codec2 ..
make -j4 install
</code></pre>

<h1>Hardware dependencies</h1>

You can choose to compile only the plugins corresponding to your hardware. In the final step to build SDRangel specify only the include and library directories that correspond to your hardware.

<h2>Airspy</h2>

<pre><code>cd /opt/build
git clone https://github.com/airspy/host.git libairspy
cd libairspy
git reset --hard 5c86e53
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/libairspy ..
make -j4 install
</code></pre>

<h2>SDRplay RSP1</h2>

<pre><code>cd /opt/build
git clone https://github.com/f4exb/libmirisdr-4.git
cd libmirisdr-4
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/libmirisdr ..
make -j4 install
</code></pre>

<h2>RTL-SDR</h2>

<pre><code>cd /opt/build
git clone https://github.com/librtlsdr/librtlsdr.git
cd librtlsdr
git reset --hard c7d970a
mkdir build; cd build
cmake -Wno-dev -DDETACH_KERNEL_DRIVER=ON -DCMAKE_INSTALL_PREFIX=/opt/install/librtlsdr ..
make -j4 install
</code></pre>

<h2>Pluto SDR</h2>

<pre><code>cd /opt/build
git clone https://github.com/analogdevicesinc/libiio.git
cd libiio
git reset --hard 5bdc242 # this is v0.17
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/libiio -DINSTALL_UDEV_RULE=OFF ..
make -j4 install
</code></pre>

Please note that you will need version 0.29 of the firmware.

<h2>BladeRF all versions</h2>

<pre><code>cd /opt/build
git clone https://github.com/Nuand/bladeRF.git
cd bladeRF/host
git reset --hard 32058c4
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/libbladeRF -DINSTALL_UDEV_RULES=OFF ..
make -j4 install
</code></pre>

<h2>HackRF</h2>

<pre><code>cd /opt/build
git clone https://github.com/mossmann/hackrf.git
cd hackrf/host
git reset --hard 9bbbbbf
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/libhackrf -DINSTALL_UDEV_RULES=OFF ..
make -j4 install
</code></pre>

<h2>LimeSDR</h2>

<pre><code>cd /opt/build
git clone https://github.com/myriadrf/LimeSuite.git
cd LimeSuite
git reset --hard 025ffa1a
mkdir builddir; cd builddir
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/LimeSuite ..
make -j4 install
</code></pre>

<h2>AirspyHF</h2>

<pre><code>cd /opt/build
git clone https://github.com/airspy/airspyhf
cd airspyhf
git reset --hard 075b8f9
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/libairspyhf ..
make -j4 install
</code></pre>

<h2>Perseus</h2>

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

<h2>XTRX</h2>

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

<h2>Soapy SDR</h2>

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

<h3>RTL-SDR</h3>

<pre><code>cd /opt/build
git clone https://github.com/pothosware/SoapyRTLSDR.git
cd SoapyRTLSDR
mkdir build; cd build
cmake -DCMAKE_INSTALL_PREFIX=/opt/install/SoapySDR  -DRTLSDR_INCLUDE_DIR=/opt/install/librtlsdr/include -DRTLSDR_LIBRARY=/opt/install/librtlsdr/lib/librtlsdr.so -DSOAPY_SDR_INCLUDE_DIR=/opt/install/SoapySDR/include -DSOAPY_SDR_LIBRARY=/opt/install/SoapySDR/lib/libSoapySDR.so ..
make -j4 install
</pre></code>

The support libraries are installed in <code>/opt/install/SoapySDR/lib/SoapySDR/modules0.7</code> (for the 0.7 version). 

<h3>HackRF</h3>

<pre><code>cd /opt/build
git clone https://github.com/pothosware/SoapyHackRF.git
cd SoapyHackRF
mkdir build; cd build
cmake -DCMAKE_INSTALL_PREFIX=/opt/install/SoapySDR -DLIBHACKRF_INCLUDE_DIR=/opt/install/libhackrf/include/libhackrf -DLIBHACKRF_LIBRARY=/opt/install/libhackrf/lib/libhackrf.so -DSOAPY_SDR_INCLUDE_DIR=/opt/install/SoapySDR/include -DSOAPY_SDR_LIBRARY=/opt/install/SoapySDR/lib/libSoapySDR.so ..
make -j4 install
</code></pre>

<h3>LimeSDR</h3>

Assuming you already have cloned LimeSuite and build it in the corresponding previous step.

<pre><code>cd /opt/build
cd LimeSuite/builddir
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/LimeSuite -DCMAKE_PREFIX_PATH=/opt/install/SoapySDR ..
make -j4 install
cp /opt/install/LimeSuite/lib/SoapySDR/modules0.7/libLMS7Support.so /opt/install/SoapySDR/lib/SoapySDR/modules0.7
</code></pre>

<h3>Soapy Remote</h3>

<pre><code>sudo apt-get install libavahi-client-dev
cd /opt/build
git clone https://github.com/pothosware/SoapyRemote.git
cd SoapyRemote
git reset --hard 4f5d717
mkdir build; cd build
cmake -DCMAKE_INSTALL_PREFIX=/opt/install/SoapySDR -DSOAPY_SDR_INCLUDE_DIR=/opt/install/SoapySDR/include -DSOAPY_SDR_LIBRARY=/opt/install/SoapySDR/lib/libSoapySDR.so ..
make -j4 install
</code></pre>

<h3>SDRplay case</h3>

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

<h1>Build SDRangel</h1>

  - This is for a 24 bit samples build. For 16 bit use <code>-DRX_SAMPLE_24BIT=OFF</code>

Additional options on cmake line for partial compilation:
  - <code>-DBUILD_SERVER=OFF</code> to compile the GUI variant only
  - <code>-DBUILD_GUI=OFF</code> to compile the server variant only

Commands are:

<pre><code>cd /opt/build
git clone https://github.com/f4exb/sdrangel.git
cd sdrangel
mkdir build; cd build
cmake -Wno-dev -DDEBUG_OUTPUT=ON -DRX_SAMPLE_24BIT=ON -DMIRISDR_DIR=/opt/install/libmirisdr -DAIRSPY_DIR=/opt/install/libairspy -DAIRSPYHF_DIR=/opt/install/libairspyhf -DBLADERF_DIR=/opt/install/libbladeRF -DHACKRF_DIR=/opt/install/libhackrf -DRTLSDR_DIR=/opt/install/librtlsdr -DLIMESUITE_DIR=/opt/install/LimeSuite -DIIO_DIR=/opt/install/libiio -DCM256CC_DIR=/opt/install/cm256cc -DDSDCC_DIR=/opt/install/dsdcc -DSERIALDV_DIR=/opt/install/serialdv -DMBE_DIR=/opt/install/mbelib -DCODEC2_DIR=/opt/install/codec2 -DPERSEUS_DIR=/opt/install/libperseus -DXTRX_DIR=/opt/install/xtrx-images -DSOAPYSDR_DIR=/opt/install/SoapySDR -DCMAKE_INSTALL_PREFIX=/opt/install/sdrangel ..
make -j4 install
</code></pre>

<h1>Run SDRangel</h1>

For the GUI variant in a terminal do <code>/opt/install/sdrangel/bin/sdrangel</code>

For the server variant check the Wiki pages "SDRangel server with supervisor ..." corresponding to your Linux distribution