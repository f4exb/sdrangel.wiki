Work in progress...

<h2>Invoke the program</h2>

  - In Linux when compiled from source as per instructions type this command in a terminal: `/opt/install/sdrangel/bin/sdrangel`
  - In Linux when using hte binary distributions type this command in a terminal: `/opt/sdrangel/bin/sdrangel`
  - In Windows from the unzipped archive double click on `sdrangel.exe`

<h2>Run the program</h2>

You will start with a default "File source" device as the first receiver and no baseband channels. The main window will look like this:

To actually start streaming I/Q samples from a device and add baseband channels to hear or see demodulated signals you need to locate the "Sampling devices control" widget:

Start by selecting a device. If you have a supported device attached and the plugins were loaded correctly it should appear on the list. Let's take an example with RTL-SDR:

Then you will need to add a baseband channel. Let's suppose you want to demodulate narrow band FM (NFM). You select the "NFM demodulator" from the combo list below the device name and press the "+" button to add the channel to the passband:

You may add more channels of any kind thus listening to multiple channels simultaneously with possible different modulation schemes.

The delta frequency dial of the channel can be used to move the center frequency of the channel in the passband. You may also drag and drop the central line in the main spectrum window:

Eventually you will start the actual streaming by pressing the start button:

The same button can be used to stop streaming. This is recommended before changing to another sampling device.
