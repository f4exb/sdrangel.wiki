<h2>Prerequisite for Windows distribution</h2>

If you do not have the Visual C++ runtime already installed you will have to install the Visual C++ runtime environment `vc_redist.x64.exe` from [Microsoft](https://support.microsoft.com/en-gb/help/2977003/the-latest-supported-visual-c-downloads).

<h2>Linux udev rules</h2>

Your hardware will not be accessible if the udev rules are not set. It may or may not be the case depending on the interaction with other installation procedures. In any case you may want to check [this repository](https://github.com/f4exb/sdrangel-docker/tree/master/udev-rules) where rules for all hardware known to SDRangel are stored.

<h2>Invoke the program</h2>

  - In Linux when compiled from source as per instructions type this command in a terminal: `/opt/install/sdrangel/bin/sdrangel`
  - In Linux when using the binary distributions an icon should appear in the menu. The binary is in `/usr/bin` so it can also run as `sdrangel` command in a terminal. However if you run in a terminal you have to allow access to the libraries that are not in the standard path by typing `export LD_LIBRARY_PATH=/usr/lib/sdrangel` before running the `sdrangel` command 
  - In Windows from the unzipped archive double click on `sdrangel.exe`

<h2>Run the program</h2>

You will start with a default "File source" device as the first receiver and no baseband channels. The main window will look like this:

[[/images/quick/quick_01.png|First start]]

To actually start streaming I/Q samples from a device and add baseband channels to hear or see demodulated signals you need to locate the "Sampling devices control" widget:

[[/images/quick/quick_02.png|Sampling devices control]]

Start by selecting a device by pushing the button with a finger icon a the right of the "FileSource" display:

[[/images/quick/quick_03.png|Select a sampling device]]

Next click near the combo box arrow to open the list of available devices:

[[/images/quick/quick_05.png|Select a sampling device]]

If you have a supported device attached and the plugins were loaded correctly the one you re looking for should appear on the list. Let's take an example with RTL-SDR:

[[/images/quick/quick_06.png|Select RTL-SDR]]

Select it from the list and then click "OK" in the dialog.

Then you will need to add a baseband channel. Click on the arrow in the combo box below the selected device (now RTL-SDR):

[[/images/quick/quick_07.png|Select a channel]]

Let's suppose you want to demodulate narrow band FM (NFM). You select the "NFM demodulator" from the combo list and press the "+" button to add the channel to the passband:

[[/images/quick/quick_08.png|Select NFM demod channel]]

You may add more channels of any kind thus listening to multiple channels simultaneously with possible different modulation schemes.

The main window should now look like this:

[[/images/quick/quick_09.png|Almost ready]]

  - The center frequency of the passband can be controlled from the main dial of the device interface display (1)
  - The offset frequency (delta) of the channel center within the passband can be set with the channel dial (2)
  - To start streaming you have to press the "play" button (3). The same button can be used to stop streaming later. It is recommended to stop streaming before changing device.
  
After some tuning you can eventually see something like this:

[[/images/quick/quick_10.png|Almost ready]]

This is a very brief introduction on how to get you started quickly. Please read the other pages of the Wiki in particular to get the details of device and channel plugins.

