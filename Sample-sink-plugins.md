# Sample sink plugins

SDRangel can produce I/Q samples to be sent to a hardware device or a file. The plugins documented here are:

## BladeRF classic Output plugin

This plugin is used to send the I/Q data to the transmitter (Tx) side of a BladeRF classic (v.1 or first generation) device. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesink/bladerf1output/readme.md)

## BladeRF 2.0 micro Output plugin

This plugin is used to send the I/Q data to the transmitter (Tx) side of a BladeRF 2.0 micro (second generation) device. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesink/bladerf2output/readme.md)

## HackRF Output plugin

This plugin is used to send the I/Q data to the transmitter (Tx) side of a HackRF device. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesink/hackrfoutput/readme.md)

## LimeSDR Output plugin

This plugin is used to send the I/Q data to the transmitter (Tx) side of a LimeSDR device. Both Tx channels can run concurrently in the same SDRangel instance. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesink/limesdroutput/readme.md)

## PlutoSDR Output plugin

This plugin is used to send the I/Q data to the transmitter (Tx) side of a PlutoSDR device. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesink/plutosdroutput/readme.md)

## File Sink plugin

This plugin is used to write the generated I/Q data to a file in .sdriq format i.e. S16LE complex samples with a header giving the center frequency (arbitrary), sample rate and starting time stamp. More information with a description of the user interface can be found [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesink/filesink/readme.md)

## SDRdaemon sink plugin

This plugin is used to send the generated I/Q data to a remote SDRangel instance running the Daemon source channel plugin over UDP with FEC protection. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesink/sdrdaemonsink/readme.md). Please note that this works in Linux only.

## SoapySDR output plugin

This output sample sink plugin sends its samples to a device interfaced with [SoapySDR](https://github.com/pothosware/SoapySDR/wiki). The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesink/soapysdroutput/readme.md).

## XTRX output plugin

This output sample sink plugin sends its samples to a XTRX device. Support is experimental, designed for Linux and available only from source. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesink/xtrxoutput/readme.md).
