# Sample source plugins

I/Q samples to be processed in SDRangel are retrieved from a hardware device, a file or the network using plugins. The plugins documented here are:

## Airspy Input plugin

This plugin is used to get the I/Q data from an Airspy or Airspy Mini device. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesource/airspy/readme.md)

## BladeRF Input plugin

This plugin is used to get the I/Q data from the receiver (Rx) side of a BladeRF device. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesource/bladerfinput/readme.md)

## HackRF Input plugin

This plugin is used to get the I/Q data from a HackRF device in Rx mode. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesource/hackrfinput/readme.md)

## LimeSDR Input plugin

This plugin is used to get the I/Q data from a LimeSDR device in Rx mode. Both Rx channels can run concurrently in the same instance of SDRangel. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesource/limesdrinput/readme.md)

## RTL-SDR plugin

This plugin is used to get the I/Q data from a RTL-SDR device. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesource/rtlsdr/readme.md)

## SDRdaemon plugin

This plugin is used to get the I/Q data from a distant instance of the [SDRdaemon utility](https://github.com/f4exb/sdrdaemon) over UDP. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesource/sdrdaemon/readme.md)

## SDRdaemon plugin

Based on the same [SDRdaemon utility](https://github.com/f4exb/sdrdaemon) mentioned above this plugin fetches the I/Q data over UDP from a distant instance of the SDRdaemon utility with FEC protection. The user interface signficantly different than the plain SDRdaemon  one is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesource/sdrdaemonfec/readme.md)

## SDRplay RSP1

This plugin is used to get the I/Q data from a SDRplay RSP1 device. Please note that it works in Linux only. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesource/sdrplay/readme.md)

## Undocumented yet plugins

  - FCDPro
  - FCDPRo+
  - File Source
