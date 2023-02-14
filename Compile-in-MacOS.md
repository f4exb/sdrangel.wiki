# Build for Mac using Macports

## Prerequisites

  * Install XCode from AppStore
  * Install MacPorts from: https://www.macports.org/install.php

## Build and run

In a terminal, run:

    sudo port selfupdate
    port search sdrangel
    sudo port install sdrangel
    sdrangel

# Build for Mac 

## Prerequisites

  * Install XCode from AppStore (If building on Mojave, use Xcode 11.3.1 from Apple developer website, rather than App Store)
  * Install Qt 5.15.2 from https://www.qt.io/download  (Installed in $HOME/Qt) (This includes cmake)
  * Install git from https://git-scm.com/download/mac if using latest XCode - not needed for XCode 11.3.1
  * Install svn (Subversion) if not installed as part of XCode
  * Install SDRPlay API from SDRplay.com (Catalina version SDRplay_RSP_API-MaxOSX-3.07.3.pkg) - Installs headers in to /usr/local
  * Install Python 3 from https://www.python.org/downloads/
  * Install pip and other python packages:

```apache
    python3 -m pip install --upgrade pip 
    pip3 install numpy mako requests Cheetah3
```

  * Create directories:

```apache
    sudo mkdir -p /opt/build
    sudo chown $USER:staff /opt/build
    sudo mkdir -p /opt/install
    sudo chown $USER:staff /opt/install
```

  * Install nasm (needed for FFMpeg)

```apache
    cd /opt/install
    curl -Ok https://www.nasm.us/pub/nasm/releasebuilds/2.15.05/macosx/nasm-2.15.05-macosx.zip
    unzip nasm-2.15.05-macosx.zip
```

  * Compile pkg-config

```apache
    cd /opt/build
    curl -Ok https://pkg-config.freedesktop.org/releases/pkg-config-0.29.2.tar.gz
    tar xf pkg-config-0.29.2.tar.gz 
    cd pkg-config-0.29.2
    mkdir build
    cd build
    ../configure --prefix=/opt/install/pkg-config-0.29.2 --with-internal-glib
    make all install
```

   * Set up PATH environment variable:

```apache
    export QT_DIR=$HOME/Qt/
    export PATH=$QT_DIR/5.15.2/clang_64/bin:$PATH
    export PATH=$QT_DIR/Tools/CMake/CMake.app/Contents/bin:$PATH
    export PATH=/opt/install/pkg-config-0.29.2/bin:$PATH
    export PATH=/opt/install/nasm-2.15.05:$PATH
```

## Download and build SDRangel

    cd /opt/build
    git clone https://github.com/f4exb/sdrangel.git
    cd sdrangel
    git submodule update --init --recursive
    mkdir build
    cd build
    cmake -Wno-dev -DDEBUG_OUTPUT=ON -DENABLE_RTLSDR=ON -DENABLE_BLADERF=ON -DENABLE_AIRSPY=ON -DENABLE_AIRSPYHF=ON -DENABLE_FUNCUBE=ON -DENABLE_HACKRF=ON -DENABLE_IIO=OFF -DENABLE_LIMESUITE=ON -DENABLE_MIRISDR=ON -DENABLE_PERSEUS=ON -DENABLE_SDRPLAY=ON -DENABLE_SOAPYSDR=OFF -DENABLE_XTRX=ON -DENABLE_USRP=ON -DENABLE_EXTERNAL_LIBRARIES=ON -DBUNDLE=ON -DRX_SAMPLE_24BIT=ON -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/install/sdrangel -DPKG_CONFIG_USE_CMAKE_PREFIX_PATH=TRUE -DCMAKE_PREFIX_PATH="$QT_DIR/5.15.2/clang_64" ..
    make package

-DBUNDLE=ON is the option to create a .dmg

If there are SSL certificate errors fetching third party code, use -DCMAKE_TLS_VERIFY=FALSE

If you have multiple versions of Python installed, you can specify which has the required packages with -DPYTHON_EXECUTABLE=/Library/Frameworks/Python.framework/Versions/3.8/bin/python3

Use -DCMAKE_VERBOSE_MAKEFILE:BOOL=ON to get make to display commands it is executing.

When building a release, use -DARCH_OPT=nehalem so that AVX instructions aren't used, as some older CPUs do not have them (Will require SSE4_2).
