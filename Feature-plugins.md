# Feature plugins

This type of plugin is different from device and channel plugins and apply a particular piece of functionality that can interact and control device and channel plugins.

## Automatic Frequency Control (AFC)

This plugin makes the link between a frequency tracker and other channels in order to have them controlled by the frequency tracker. Thus it closes the loop to effectively make an automatic frequency control system. The user interface is described [here](https://github.com/f4exb/sdrangel/tree/master/plugins/feature/afc/readme.md) 

## (De)modulator analyzer

This plugin can be used to analyze the real demodulated signal from some Rx channel plugins. It can also be used to view the modulating signal of some Tx channel plugins. The user interface is described [here](https://github.com/f4exb/sdrangel/tree/master/plugins/feature/demodanalyzer/readme.md) 

## GS-232 Rotator Controller

The GS-232 Rotator Controller feature plugin allows SDRangel to send commands to GS-232 rotators. The user interface is described [here](https://github.com/f4exb/sdrangel/tree/master/plugins/feature/gs232controller/readme.md)

## RigCtl server

The RigCtl server plugin allows SDRangel to be controlled via Hamlib's rigctld protocol. The user interface is described [here](https://github.com/f4exb/sdrangel/tree/master/plugins/feature/rigctlserver/readme.md)

## Simple PTT

This plugin controls switchover between a Rx (Device source) and Tx (Device sink). It is intentionally KISS in order to serve as a model to build other feature plugins. The user interface is described [here](https://github.com/f4exb/sdrangel/tree/master/plugins/feature/simpleptt/readme.md)

## VOR localizer

This plugin can control and receive information from single channel VOR demodulators (see [VOR single channel demodulator](../../channelrx/demodvorsc/readme.md) for details) and collate information from multiple VOR demodulators in order to show your position on a map. The user interface is described [here](https://github.com/f4exb/sdrangel/tree/master/plugins/feature/vorlocalizer/readme.md)