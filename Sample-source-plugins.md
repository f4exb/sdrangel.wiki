# Sample source plugins

I/Q samples to be processed in SDRangel are retrieved from a hardware device, a file or the network using plugins. The plugins documented here are:

## BladeRF input plugin

This plugin is used to get the I/Q data from the receiver (Rx) side of a BladeRF device. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesource/bladerfinput/readme.md)

## SDRdaemon plugin

This plugin is used to get the I/Q data from a distant instance of the [SDRdaemon utility](https://github.com/f4exb/sdrdaemon) over UDP. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesource/sdrdaemon/readme.md)