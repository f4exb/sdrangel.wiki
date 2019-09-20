# Sample source plugins

I/Q samples to be processed in SDRangel are retrieved from a hardware device, a file or the network using plugins. The plugins documented here are:

## AirspyHF plugin

This plugin is used to get the I/Q data from an AirspyHF device. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesource/airspyhf/readme.md)

## BladeRF classic Input plugin

This plugin is used to get the I/Q data from the receiver (Rx) side of a BladeRF classic (v.1 or first generation) device. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesource/bladerf1input/readme.md)

## BladeRF 2.0 micro Input plugin

This plugin is used to get the I/Q data from the receiver (Rx) side of a BladeRF 2.0 micro (second generation) device. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesource/bladerf2input/readme.md)

## File input plugin

This plugin is used to read the I/Q data from a file previously saved with the record option (`.sdriq` format). The user interface is described [here](https://github.com/f4exb/sdrangel/tree/master/plugins/samplesource/fileinput)

## FunCube Dongle (FCD) Pro input plugin

This plugin is used to get the I/Q data from a FCD Pro device. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesource/fcdpro/readme.md)

## FunCube Dongle (FCD) Pro+ input plugin

This plugin is used to get the I/Q data from a FCD Pro+ device. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesource/fcdproplus/readme.md)

## HackRF Input plugin

This plugin is used to get the I/Q data from a HackRF device in Rx mode. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesource/hackrfinput/readme.md)

## LimeSDR Input plugin

This plugin is used to get the I/Q data from a LimeSDR device in Rx mode. Both Rx channels can run concurrently in the same instance of SDRangel. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesource/limesdrinput/readme.md)

## Perseus plugin

This plugin is used to get the I/Q data from a Perseus device. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesource/perseus/readme.md). Because this devices communicates using 24 bit I/Q samples it is only present if the RX_SAMPLE_24BIT cmake option is set. Linux packages are build this way and therefore have this plugin present.

## PlutoSDR Input plugin

This plugin is used to get the I/Q data from a PlutoSDR device in Rx mode. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesource/plutosdrinput/readme.md)

## RTL-SDR plugin

This plugin is used to get the I/Q data from a RTL-SDR device. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesource/rtlsdr/readme.md)

## SDRdaemon source plugin

This plugin is used to get the I/Q data from a remote SDRangel instance running the Daemon sink channel plugin over UDP with FEC protection. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesource/sdrdaemonsource/readme.md). Please note that this works in Linux only.

## SDRplay RSP1

This plugin is used to get the I/Q data from a SDRplay RSP1 device. Please note that it works in Linux only. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesource/sdrplay/readme.md)

## SoapySDR input plugin

This input sample source plugin gets its samples from a device interfaced with [SoapySDR](https://github.com/pothosware/SoapySDR/wiki). The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesource/soapysdrinput/readme.md)

## XTRX input plugin

This plugin is used to get the I/Q data from a  XTRX device. Support is experimental, designed for Linux and available only from source. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesource/xtrxinput/readme.md)


## Test source plugin

This plugin does not connect to any device. Instead it generates samples on its own for various testing purposes in the rest of the application. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesource/testsource/readme.md)

## File source plugin

This plugin does not connect to any device either. It takes the sample stream from a record file previously recorded with the record button on the other plugins or the File sink plugin. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/samplesource/filesource/readme.md)

## Undocumented yet plugin

  - Airspy

