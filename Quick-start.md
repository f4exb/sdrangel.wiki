<h2>Brief introduction</h2>

SDRangel uses [sample source plugins](/f4exb/sdrangel/wiki/Sample-source-plugins) to collect I/Q samples from a hardware device. Then in the passband returned possibly decimated one or more [channel Rx plugins](/f4exb/sdrangel/wiki/Channel-Rx-plugins) can be used to demodulate, decode or analyze some part of this spectrum.

Conversely SDRangel uses [sample sink plugins](https://github.com/f4exb/sdrangel/wiki/Sample-sink-plugins-(Tx-devices)) to send I/Q samples to a hardware device. One or more [channel Tx plugins](/f4exb/sdrangel/wiki/Channel-Tx-plugins) can be used to produce modulated samples that are mixed into a transmission passband with possible subsequent interpolation before being sent to the device or written to file.

You can check out the [discussion group](https://groups.io/g/sdrangel)

The Main Window interface is described [here](https://github.com/f4exb/sdrangel/blob/master/sdrgui/readme.md)

Doing the first steps with this program is presented in paragraph "Running the program" but before jumping in make sure you check all the paragraphs below.

<h2>Getting the program</h2>

<h3>Compiling from source</h3>

This is one of the recommended ways. Instructions assume the operating system is Linux with a Ubuntu 18.04 distribution. Detailed instructions can be found [here](https://github.com/f4exb/sdrangel/wiki/Compile-from-source-in-Linux). 

<h3>Building a Docker image</h3>

This is the other recommended way and applies to a Linux system with Docker installed. The Docker files and help scripts are found in the [sdrangel-docker](https://github.com/f4exb/sdrangel-docker) ancillary project more specifically in the `sdrangel` folder. This saves you the hassle to build manually from source and as images are regularly built with the Dockerfile it follows the most up to date recipe. 

<h3>Installing a binary distribution</h3>

This applies when neither of the two previous possibilities apply. Although it is possible to build an installer for Windows on your own system most Windows users will rather use the distributed installer. For each release from the `master` branch the CI/CD system will ship two archives for the corresponding release in the [releases](https://github.com/f4exb/sdrangel/releases) section.

<h4>Installer for Windows 10</h4>

The binary is built at CI/CD premises on a Windows server 2016 VM with MSVC 2017 and thus applies in this context which also encompasses Windows 10 for the desktop environments. This does not apply to any other flavor of Windows.

The archive is a self extracting installer *sdrangel-&lt;vesion&gt;-win64.exe* that you invoke by double clicking on the downloaded copy. You have to follow the different menus to install the program in a default location or a different location of your choice.

<h4>Archive for Linux Ubuntu 18.04</h4>

The binary is built at CI/CD premises on a Linux Ubuntu 18.04 VM using gcc and thus applies in this context. This does not apply to any other Linux distribution including other releases of Ubuntu.

The archive is a tar gzipped archive *sdrangel-&lt;run&gt;-master.tar.gz* of a *sdrangel-&lt;run&gt;-master* directory where the following files can be found:
  - *sdrangel_&lt;version&gt;-amd64.deb* is a Debian package that can be installed with *sudo apt-get install sdrangel_&lt;version&gt;-amd64.deb* command. Occasionnally after this command you may have to force the installation of dependencies with the *sudo apt-get -f install* command.
  - *sdrangel_&lt;version&gt;-amd64.changes* is a formatted text file with the changelog and other pieces of information related to the release. You may find a MD5 checksum of the files contained in the release.
  - *sdrangel_&lt;version&gt;-amd64.buildinfo* is a list of all dependencies and environment variables used during the build
  - *sdrangel_&lt;version&gt;-amd64.build* is the complete log of the build  

Note that for some releases a *sdrangel-&lt;run&gt;-dev.tar.gz* archive is produced instead but since it is at a point where dev and master branches join it is the exact same thing as master

<h4>Snap, Flatpak and the like</h4>

Not supported.

<h4>Other distributions (OpenSuSE, Arch...)</h4>

Not supported directly. Please contact the maintainer of these packages.

<h2>Before you run</h2>

<h3>Prerequisite for Windows distribution</h3>

If you do not have the Visual C++ runtime already installed you will have to install the Visual C++ runtime environment `vc_redist.x64.exe` from [Microsoft](https://support.microsoft.com/en-gb/help/2977003/the-latest-supported-visual-c-downloads).

<h3>Linux udev rules</h3>

Your hardware will not be accessible if the udev rules are not set. It may or may not be the case depending on the interaction with other programs installation procedures. In any case you may want to check [this repository](https://github.com/f4exb/sdrangel-docker/tree/master/udev-rules) where rules for all hardware known to SDRangel are stored.

<h2>Invoke the program</h2>

<h3>Linux</h3>

<h4>Compiled from source</h4>

When compiled from source as per instructions above type this command in a terminal: `/opt/install/sdrangel/bin/sdrangel`

<h4>Running in a Docker container</h4>

For details you can follow instructions in the [sdrangel-docker](https://github.com/f4exb/sdrangel-docker) project. To summarize:

  - Standalone: use the `run.sh` script in [sdrangel-docker/sdrangel](https://github.com/f4exb/sdrangel-docker/tree/master/sdrangel)
  - In a compose stack: use the `run.sh` script in [sdrangel-docker/compose](https://github.com/f4exb/sdrangel-docker/tree/master/compose)

<h4>Running from binary distribution</h4>

An icon should appear in the menu. The binary is in `/usr/bin` so it can also run as `sdrangel` command in a terminal. Most importantly if you run in a terminal you have to allow access to the libraries that are not in the standard path by typing `export LD_LIBRARY_PATH=/usr/lib/sdrangel` before running the `sdrangel` command 

<h3>Windows</h3>

Assuming you have installed the software with the distributed installer an icon should appear in the recently installed applications. You can then move this icon to a convenient place for you. The program is invoked by clicking on the icon.

It is also possible to invoke `sdrangel.exe` from the command line in the directory where it has been installed or prefixed with the path where it has been installed.

<h2>Running the program</h2>

You will start with a default "File source" device as the first receiver and no baseband channels. The main window will look like this:

![Quick 01](images/quick/quick_01.png)

To actually start streaming I/Q samples from a device and add baseband channels to hear or see demodulated signals you need to change the device with the change device icon in the top bar of the device panel:

![Quick 02](images/quick/quick_02.png)

This opens a dialog to let you choose the new device

Click near the combo box arrow to open the list of available devices:

![Quick 05](images/quick/quick_05.png)

If you have a supported device attached and the plugins were loaded correctly the one you re looking for should appear on the list. Let's take an example with RTL-SDR:

![Quick 06](images/quick/quick_06.png)

Select it from the list and then click "OK" in the dialog.

Then you will need to add a baseband channel. Move on to the channels panel and click on the circled plus icon:

![Quick 07](images/quick/quick_07.png)

This opens a dialog to let you choose the channel type to add.

Let's suppose you want to demodulate narrow band FM (NFM). You select the "NFM demodulator" from the combo list and press the `Apply` button to add the channel to the passband. 

![Quick 08](images/quick/quick_08.png)

You may add more channels of any kind by selecting the channel tyoe and press the `Apply` button again. Thus you can listenin to multiple channels simultaneously with possible different modulation schemes.

When you are done you can close the dialog with the `Close` button.

The main window should now look like this:

![Quick 09](images/quick/quick_09.png)

  - The center frequency of the passband can be controlled from the main dial of the device interface display (1)
  - The offset frequency (delta) of the channel center within the passband can be set with the channel dial (2)
  - To start streaming you have to press the "play" button (3). The same button can be used to stop streaming later. It is recommended to stop streaming before changing device.
  
After some tuning you can eventually see something like this:

![Quick 10](images/quick/quick_10.png)

This is a very brief introduction on how to get you started quickly. Please read the other pages of the Wiki in particular to get the details of device and channel plugins.
