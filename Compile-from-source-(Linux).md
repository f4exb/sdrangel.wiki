<h1>Introduction</h1>

Work in progress...

The procedure descibed here applies to the Linux system and assumes <code>/opt/build</code> is the base for the sources used to build and <code>/opt/installation</code> is the base for the installation directories. You may change these locations at your will like using your home directory for the sources but it is strongly advised not to use the system directories for installation (<code>/usr, /usr/local</code>).

As a general prerequisite you should have the following packages installed:

Debian systems (Debian, Ubuntu, Raspbian, Armbian):

<pre><code>sudo apt-get install git cmake g++ pkg-config autoconf automake libtool libfftw3-dev libusb-1.0-0-dev libusb-dev qt5-default qtbase5-dev qtchooser libqt5multimedia5-plugins qtmultimedia5-dev qttools5-dev qttools5-dev-tools libqt5opengl5-dev qtbase5-dev libboost-all-dev libasound2-dev pulseaudio libopencv-dev libsqlite3-dev libxml2-dev bison flex ffmpeg libavcodec-dev libavformat-dev</code></pre>

In addition for Raspbian: <code>sudo apt-get install freeglut3-dev</code>

OpenSUSE:

<pre><code>sudo zypper install git cmake fftw3-devel gcc-c++ autoconf automake libtool libusb-1_0-devel libqt5-qtbase-devel libQt5OpenGL-devel libqt5-qtmultimedia-devel libqt5-qttools-devel libQt5Network-devel libQt5Widgets-devel boost-devel alsa-devel pulseaudio opencv-devel bison flex</code></pre>

Arch:

<pre><code>sudo pacman -S git cmake gcc pkgconf autoconf automake libtool fftw libusb qt5-base qt5-multimedia qt5-tools boost boost-libs alsa-lib pulseaudio bison flex</code></pre>

<h2>Non-hardware dependencies</h2>

<h3>CM265cc</h3>

<pre><code>cd /opt/build
git clone https://github.com/f4exb/cm256cc.git
cd cm256cc
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/cm256cc ..
make -j4 install
</code></pre>

<h3>MBElib</h3>

<pre><code>cd /opt/build
git clone https://github.com/szechyjs/mbelib.git
cd mbelib
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/mbelib ..
make -j4 install
</code></pre>

<h3>SerialDV</h3>

<pre><code>cd /opt/build
git clone https://github.com/f4exb/serialDV.git
cd serialDV
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/serialdv ..
make -j4 install
</code></pre>

<h3>DSDcc</h3>

<pre><code>cd /opt/build
git clone https://github.com/f4exb/dsdcc.git
cd dsdcc
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/dsdcc -DUSE_MBELIB=ON -DLIBMBE_INCLUDE_DIR=/opt/install/mbelib/include -DLIBMBE_LIBRARY=/opt/install/mbelib/lib/libmbe.so -DLIBSERIALDV_INCLUDE_DIR=/opt/install/serialdv/include/serialdv -DLIBSERIALDV_LIBRARY=/opt/install/serialdv/lib/libserialdv.so ..
make -j4 install
</code></pre>

<h2>Hardware dependencies</h2>

<h3>Airspy</h3>

<pre><code>cd /opt/build
git clone https://github.com/airspy/host.git libairspy
cd libairspy
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/libairspy ..
make -j4 install
</code></pre>

<h3>SDRplay RSP1</h3>

<pre><code>git clone https://github.com/f4exb/libmirisdr-4.git
cd libmirisdr-4
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/libmirisdr ..
make -j4 install
</code></pre>

<h2>RTL-SDR</h2>

<pre><code>git clone https://github.com/librtlsdr/librtlsdr.git
cd librtlsdr
mkdir build; cd build
cmake -Wno-dev -DDETACH_KERNEL_DRIVER=ON -DCMAKE_INSTALL_PREFIX=/opt/install/librtlsdr ..
make -j4 install
</code></pre>

<h3>Pluto SDR</h3>

<pre><code>git clone https://github.com/analogdevicesinc/libiio.git
cd libiio
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/libiio -DINSTALL_UDEV_RULE=OFF ..
make -j4 install
</code></pre>

<h3>BladeRF all versions</h3>

<pre><code>git clone https://github.com/Nuand/bladeRF.git
cd bladeRF/host
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/libbladeRF -DINSTALL_UDEV_RULES=OFF ..
make -j4 install
</code></pre>

<h3>HackRF</h3>
<pre><code>git clone https://github.com/mossmann/hackrf.git
cd hackrf/host
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/libhackrf -DINSTALL_UDEV_RULES=OFF ..
make -j4 install
</code></pre>

<h3>LimeSDR</h3>

<pre><code>git clone https://github.com/myriadrf/LimeSuite.git
cd LimeSuite
mkdir builddir; cd builddir
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/LimeSuite ..
make -j4 install
</code></pre>

<h3>AirspyHF</h3>

<pre><code>git clone https://github.com/f4exb/airspyhf.git
cd airspyhf
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/libairspyhf ..
make -j4 install
</code></pre>

<h3>Perseus</h3>

<pre><code>git clone https://github.com/f4exb/libperseus-sdr.git
cd libperseus-sdr
git checkout fixes
mkdir build; cd build
cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=/opt/install/libperseus ..
make
make install
</code></pre>

# Soapy SDR:
git clone /shared/softs/SoapySDR.git
cd SoapySDR
mkdir build; cd build
sudo pacman -S doxygen # optional
cmake -DCMAKE_INSTALL_PREFIX=/opt/install/SoapySDR ..
make -j4 install
