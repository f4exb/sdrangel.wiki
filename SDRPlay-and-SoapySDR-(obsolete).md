This is how SDRplay support used to be built with the binary only library and is now obsolete. This note is kept for reference as including binary only libraries can be done in a similar way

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
git clone https://github.com/pothosware/SoapySDRPlay.git
cd SoapySDRPlay
git reset --hard "soapy-sdrplay-0.2.0"
mkdir build; cd build
cmake -DCMAKE_INSTALL_PREFIX=/opt/install/SoapySDR -DLIBSDRPLAY_INCLUDE_DIRS=/opt/install/libsdrplay/include -DLIBSDRPLAY_LIBRARIES=/opt/install/libsdrplay/lib/libmirsdrapi-rsp.so -DSOAPY_SDR_INCLUDE_DIR=/opt/install/SoapySDR/include -DSOAPY_SDR_LIBRARY=/opt/install/SoapySDR/lib/libSoapySDR.so ..
make -j4 install
</code></pre>

Before starting any program that uses it (thus SDRangel) you will have to add <code>/opt/install/libsdrplay/lib</code> to the <code>LD_LIBRARY_PATH</code> system variable with <code>export LD_LIBRARY_PATH=/opt/install/libsdrplay/lib:$LD_LIBARY_PATH</code>
