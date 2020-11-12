# Sample MIMO plugins 

These device plugins capture multiple synchronous I/Q streams from a MIMO device like Lime USB (2x2), BladeRF v.2 or micro (2x2), XTRX (2x2). Note that it is assumed that streams are synchronous but this is only guaranteed by the hardware or firmware of the device.

## BladeRF 2.0 micro MIMO plugin

This plugin is used to receive or send the I/Q data streams of a BladeRF 2.0 micro (second generation) device. The user interface is described [here](https://github.com/f4exb/sdrangel/tree/master/plugins/samplemimo/bladerf2mimo/readme.md)

## LimeSDR MIMO plugin

This plugin is used to to receive or send the I/Q data streams of a LimeSDR device. It works with Lime USB and Lime Mini but Lime Mini has only one Rx and one Tx stream so using the MIMO plugin has no real interest. The user interface is described [here](https://github.com/f4exb/sdrangel/tree/master/plugins/samplemimo/limesdrmimo/readme.md)

## Metis (HPSDR) MISO plugin

This plugin is mainly intended to be used to process samples to/from a Red Pitaya board with Pavel's HPSDR compatible applications. In all implementations the protocol supports only one transmitter hence the "SO" (Single Output) naming. More details and user interface description are available [here](https://github.com/f4exb/sdrangel/tree/master/plugins/samplemimo/metismiso/readme.md)

## Test Multiple Input source plugin

This plugin is used to produce a multiple input streams combination internally for testing purposes. The user interface is described [here](https://github.com/f4exb/sdrangel/tree/master/plugins/samplemimo/testmi/readme.md)

## Test Multiple synchronous Output plugin

This plugin is used to simulate a 2x MO device respecting the synchronization of streams and that can be used for testing. The user interface is described [here](https://github.com/f4exb/sdrangel/tree/master/plugins/samplemimo/testmosync/readme.md)

## XTRX MIMO plugin

This plugin is used to to receive or send the I/Q data streams of a XTRX device. The user interface is described [here](https://github.com/f4exb/sdrangel/tree/master/plugins/samplemimo/xtrxmimo/readme.md)

