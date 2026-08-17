<h2>Brief introduction</h2>

SDRangel uses [sample source plugins](/f4exb/sdrangel/wiki/Sample-source-plugins) to collect I/Q samples from a hardware device. Then in the passband returned possibly decimated one or more [channel Rx plugins](/f4exb/sdrangel/wiki/Channel-Rx-plugins) can be used to demodulate, decode or analyze some part of this spectrum.

Conversely SDRangel uses [sample sink plugins](https://github.com/f4exb/sdrangel/wiki/Sample-sink-plugins-(Tx-devices)) to send I/Q samples to a hardware device. One or more [channel Tx plugins](/f4exb/sdrangel/wiki/Channel-Tx-plugins) can be used to produce modulated samples that are mixed into a transmission passband with possible subsequent interpolation before being sent to the device.

The UI is organized in workspaces inside which you place the different components UIs: device, main spectrum, channels, features. These UIs can be resized and moved freely to let you compose the global UI at your convenience. You can have multiple workspaces and move components across workspaces. By default workspaces are stacked upon each other and can be switched using the side tabs to bring up the selected workspace on the top of the display. Workspaces are placed in a docking area and therefore can be docked out to be moved to another screen in a multiple screen setup for example.

You can check out the [discussion group](https://groups.io/g/sdrangel) or [forum](https://sdrangel.org/forum/)

The Main Window interface is described [here](https://github.com/f4exb/sdrangel/blob/master/sdrgui/readme.md)

Doing the first steps with this program is presented in paragraph "Running the program" but before jumping in make sure you check all the paragraphs below.

<h2>Getting the program</h2>

<h3>Compiling from source</h3>

This is one of the recommended ways. Detailed instructions can be found for [Ubuntu Linux](https://github.com/f4exb/sdrangel/wiki/Compile-from-source-in-Linux), [Windows](https://github.com/f4exb/sdrangel/wiki/Compile-in-Windows) and [Mac](https://github.com/f4exb/sdrangel/wiki/Compile-in-MacOS).

<h3>Building a Docker image</h3>

This is the other recommended way and applies to a Linux system with Docker installed. The Docker files and help scripts are found in the [sdrangel-docker](https://github.com/f4exb/sdrangel-docker) ancillary project more specifically in the `sdrangel` folder. This saves you the hassle to build manually from source and as images are regularly built with the Dockerfile it follows the most up to date recipe.

<h3>Installing a binary distribution</h3>

This applies when neither of the two previous possibilities apply. Although it is possible to build an installer for Windows on your own system most Windows users will rather use the distributed installer. For each release from the `master` branch the CI/CD system will ship two archives for the corresponding release in the [releases](https://github.com/f4exb/sdrangel/releases) section.

<h4>Installer for Windows 10 & 11</h4>

The binary is built with the Actions CI/CD pipeline using MSVC 2022 and thus applies in this context and is meant to run on Windows 10 or 11. This does not apply to any other flavor of Windows.

The archive contains a self extracting installer *sdrangel-&lt;version&gt;-win64.exe* that you invoke by double clicking on it. You have to follow the different menus to install the program in a default location or a different location of your choice.

<h4>Archive for Linux Ubuntu 22.04</h4>

The binary is built in a **Ubuntu 22.04** based Docker image using gcc and thus applies in this context. This does not apply to any other Linux distributions including other releases of Ubuntu.

The archive is a tar gzipped archive *sdrangel-&lt;run&gt;-master.tar.gz* of a *sdrangel-&lt;run&gt;-master* directory where the following files can be found:
  - *sdrangel_&lt;version&gt;-amd64.deb* is a Debian package that can be installed with *sudo apt-get install ./sdrangel_&lt;version&gt;-amd64.deb* command. Occasionnally after this command you may have to force the installation of dependencies with the *sudo apt-get -f install* command.
  - *sdrangel_&lt;version&gt;-amd64.changes* is a formatted text file with the changelog and other pieces of information related to the release. You may find a MD5 checksum of the files contained in the release.
  - *sdrangel_&lt;version&gt;-amd64.buildinfo* is a list of all dependencies and environment variables used during the build
  - *sdrangel_&lt;version&gt;-amd64.build* is the complete log of the build

Note that for some releases a *sdrangel-&lt;run&gt;-dev.tar.gz* archive is produced instead but since it is at a point where dev and master branches join it is the exact same thing as master

<h4>Snap</h4>

The Snap Store contains a binary that can run on a variety of Linux distributions with Snap installed, including Ubuntu, Arch, Fedora, openSUSE, Debian, CentOS and RHEL.

[![Install from the Snap Store](https://snapcraft.io/static/images/badges/en/snap-store-white.svg)](https://snapcraft.io/sdrangel)

In order to use USB SDRs or record audio, permissions need to be granted either under Settings > Apps > SDRangel (check "Access USB hardware directly" and "Record Audio"), or from a terminal, by running:

    sudo snap connect sdrangel:raw-usb
    sudo snap connect sdrangel:audio-record

SDRs not currently supported in the snap include SDRplay, Perseus and XTRX.

Snap's sandboxing can potentially interfere with some of SDRangel's functionality. If you see any problems, please try enabling additional relevant permissions. If that doesn't help, open an [issue](https://github.com/f4exb/sdrangel/issues).

Run with `/snap/bin/sdrangel`

<h4>Flatpak</h4>

An [SDRangel flatpak](https://flathub.org/apps/org.sdrangel.SDRangel) that can run on a variety of Linux distributions can be installed with: `flatpak install flathub org.sdrangel.SDRangel` and then run with `flatpak run org.sdrangel.SDRangel`

Flatpak specific issues should be reported [here](https://github.com/flathub/org.sdrangel.SDRangel/issues)

SDRs not currently supported in the flatpak include BladeRF and SDRplay via v3 API.

<h4>Fedora</h4>

Install from the command line, with: `dnf install sdrangel`

Note that the following plugins are not yet included: Satellite Tracker, DAB Demod, APT Demod, DSD Demod.

<h4>Other distributions (OpenSuSE, Arch...)</h4>

Not supported directly. Please contact the maintainer of these packages.

<h4>Mac O/S</h4>

For most releases you will find a `.dmg` file. After downloading, click the .dmg file, then drag the SDRangel icon in to Applications.

For the arm64 build, MacOS Ventura 13.6.1 or newer is required.

<h4>Android</h4>

Install from [Play Store](https://play.google.com/store/apps/details?id=org.sdrangel)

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

<h3>Mac</h3>

Use Finder and browse to Applications. The first time you run SDRangel, you may see a message saying "Apple could not verify SDRangel is free of malware", because the application is not signed. To skip this, go to System Settings > Privacy & Security > Security and click Run Anyway next to SDRangel.

<h2>Running the program</h2>

You will start with an empty workspace like this:

![Empty workspace](https://github.com/f4exb/sdrangel/assets/57259258/50a131ce-a443-4470-b0d4-58c4ced044bb)

If the toolbar is not visible, you can create a workspace by clicking on `Workspaces` then `New`.

You may want to right-click the Stack ![Stack](https://github.com/f4exb/sdrangel/assets/57259258/28931d0a-88e0-458c-b278-0b9ccd181391) button on the toolbar so that sub-windows will be placed and sized automatically in a layout similar to earlier versions of SDRangel. You can trigger auto placement anytime by left clicking the Stack button. The rest of the document assumes a freehand layout (Stack unchecked).

Create a receiver by clicking on the receiving antenna icon:

![Quick 03](images/quick_v7/quick_03.png)

Choose a receiving device...

![Quick 04](images/quick_v7/quick_04.png)

Open the drop down list or flip through with the mouse wheel and select RTL-SDR for example:

![Quick 05](images/quick_v7/quick_05.png)

Click `OK` and the receiver UI and its corresponding main spectrum is added to the workspace

![Quick 06](images/quick_v7/quick_06.png)

You can move the windows with drag/drop seizing the top left index display, title on the top or the status, absolute frequency (or empty) display at the bottom:

![Quick 08](images/quick_v7/quick_08.png)

Spectrum, channel and feature windows have the same resize and move options

To reduce the size to its minimum (shrink window) click on the "shrink" icon:

![Quick 09](images/quick_v7/quick_09.png)

More controls and menus are available that will not be detailed in this quick start. For more details please check

  - [Device window controls](https://github.com/f4exb/sdrangel/blob/master/sdrgui/device/readme.md)
  - [Main spectrum window controls](https://github.com/f4exb/sdrangel/blob/master/sdrgui/mainspectrum/readme.md)
  - [Channel window controls](https://github.com/f4exb/sdrangel/blob/master/sdrgui/channel/readme.md)
  - [Feature window controls](https://github.com/f4exb/sdrangel/blob/master/sdrgui/feature/readme.md)

Now you will add a channel to the receiver that will process samples in the bandwidth of the receiver that depends on device sample rate and decimation. In our example the bandwidth is 64 kHz and is displayed below the start button of the device window:

![Quick 10](images/quick_v7/quick_10.png)

Click on the add channel icon of the device window at the top:

![Quick 11](images/quick_v7/quick_11.png)

This opens the dialog where you can select which channel(s) to add. You can add more than one channel from this dialog by clicking  `Apply` after each (or same) selection. In this example we will select "NFM Demodulator" (Narrowband FM demoddulator) from the drpop down list:

![Quick 12](images/quick_v7/quick_12.png)

Click on `Apply` then `Close` if you are done adding channels as in this example and a NFM demodulator window appears on the workspace in the next empty space. Note that you can move the channel window around as described previously to place it anywhere at your liking.

![Quick 14](images/quick_v7/quick_14.png)

  - The center frequency of the passband can be controlled from the main dial of the device interface display (1)
  - The offset frequency (delta) of the channel center within the passband can be set with the channel dial (2) Note that this is limited to the range of the bandwidth. By moving the mouse over the &Delta;f label (4) a tooltip reminding of the available range appears. The absolute channel center frequency is displayed in the left corner of the bottom bar of the channel window (5)
  - You can start the receiver by clicking on the "start" button in the device window (3)

After some tuning you can eventually see something like this and hear some sound:

![Quick 15](images/quick_v7/quick_15.png)

Note that your setup will be saved and restored across program stop/start cycles as the default configuration. If you want to restart from scratch you have to specify the `--scratch` option on the command line. You can also save different configurations by opening a dialog from the `Preferences` / `Configuration` menu.

This is a very brief introduction on how to get you started quickly. Please read the other pages of the Wiki in particular to get the details of device and channel plugins.

You can also create transmitters and MIMO (Multiple-Input Multiple-Output) devices with the following buttons in the top bar of the workspace window:

  - Transmitters: ![Quick 16](images/quick_v7/quick_16.png)
  - MIMO: ![Quick 17](images/quick_v7/quick_17.png)
