# Channel Rx plugins

These plugins live on the reception (Rx) side. Plugins can be used as a source of audio (media in general) or display (i.e. analyzer). They work on the data received in a "channel" that is a piece of spectrum carved into the spectrum received from the input plugin.

One nice thing about this approach is that any number of different channels can be accommodated within the reception spectrum. Of course your computer hardware will set the limit.

The plugins documented here are:

## Channel analyzer plugin

This plugin has no audio output and is used to visualize and analyze signals. It has a spectrum and scope combined display the spectrum and the scope sharing the same trigger which helps in visualizing the spectrum of pulsed signals. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/chanalyzer/readme.md)

Note that the old Channel Analyzer plugin was decommissioned in favor of the "New Generation" NG suffixed plugin that was renamed simply "Channel Analyzer"

## ADS-B decoder plugin

This plugin is used to decode and visualize ADS-B messages. The user interface is described [here](https://github.com/f4exb/sdrangel/tree/master/plugins/channelrx/demodadsb/readme.md)

## ACARS demod plugin

This plugin is used to decode ACARS/HFDL/Aero messages. The user interface is described [here](https://github.com/f4exb/sdrangel/tree/master/plugins/channelrx/demodacars/readme.md)


## AIS demod plugin

This plugin is used to decode AIS messages. Messages can be sent to the AIS feature for display in the Map feature. The user interface is described [here](https://github.com/f4exb/sdrangel/tree/master/plugins/channelrx/demodais/readme.md)

## AM demod plugin

This plugin is used to listen to AM stations such as air traffic or AM broadcast. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/demodam/readme.md)

## APT demod plugin

This plugin can be used to receive NOAA satellite images transmitted using APT (Automatic Picture Transmission) signals. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/demodapt/readme.md)

## ATV demod plugin

This plugin can be used to watch amateur analog television (ATV). This is black and white and there is no sound carrier. Low refresh rates (FPS) and small number of lines are implemented to support NBTV (Narrow Band TV). The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/demodatv/readme.md)

## Broadcast FM demod plugin

This plugin is used to listen to broadcast FM stations with possible stereo output and RDS decoding. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/demodbfm/readme.md)

## Chirp Chat demod plugin (LoRa)

Chirp Chat is an experimental mode developed only in SDRangel based on chirp modulation analogous to LoRa. In fact it can also decode some LoRa messages (Spread Factors 11 and 12 with Distance Enhancement factor of 2). In modes alternative to LoRa (RTTY/ASCII) this version can work at extremely low SNR. The user interface is described [here](https://github.com/f4exb/sdrangel/tree/master/plugins/channelrx/demodchirpchat/readme.md)

## DAB/DAB+ demod plugin

This plugin can be used to demodulate DAB and DAB+ broadcast. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/demoddab/readme.md)

## DATV demod plugin

This plugin can be used to watch digital amateur analog television (DATV). Accepted standards are DVB-S and DVB-S2. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/demoddatv/readme.md)

## DSC (Digital Selective Calling) demod plugin

This plugin can be used to demodulate DSC (Digital Selective Calling) transmissions, which are short, pre-defined digital messages transmitted by marine radios. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/demoddsc/readme.md)

## DSD (Digital Speech Decoder) demod plugin

This plugin is used to listen to digital voice transmissions. At present it covers the following digital speech formats:

  - DMR/MOTOTRBO
  - D-Star
  - dPMR
  - Yaesu System Fusion (YSF) 
  - NXDN 

More information and user interface description can be found [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/demoddsd/readme.md)

## DRM demod plugin

Digital Radio Mondiale (DRM) demodulator. The user interface is described [here](https://github.com/f4exb/sdrangel/tree/master/plugins/channelrx/demoddrm/readme.md)

## DVB demod plugin

Terrestrial (DVB-T, DVB-T2) and satellite (DVB-S, DVB-S2) TV demodulator, with EPG and HbbTV. The user interface is described [here](https://github.com/f4exb/sdrangel/tree/master/plugins/channelrx/demoddvb/readme.md)

## DJI DroneID demodulator plugin

This plugin demodulates DJI DroneID signals and can plot DJI drones on the map. The user interface is described [here](https://github.com/f4exb/sdrangel/tree/master/plugins/channelrx/demoddroneie/readme.md)

## File sink plugin

This plugin can be used to record channel I/Q data. Its functionality replaces the former I/Q recording from each device user interface. The user interface is described [here](https://github.com/f4exb/sdrangel/tree/master/plugins/channelrx/filesink/readme.md)

## FreeDV demodulator plugin

This plugin can be used to demodulate and decode FreeDV signals (see: https://freedv.org). Not all modes are supported. More information and user interface description can be found [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/demodfreedv/readme.md)

## Frequency Scanner plugin

This plugin can be used to scan a range of frequencies looking for a transmission and then tune another channel (such as an AM or DSD Demod) to that frequency. Interface description can be found [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/freqscanner/readme.md)

## Heat Map plugin

This plugin can be used to generate a heat map based on RF channel power.
More information and user interface description can be found [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/heatmap/readme.md)

## IEEE 802.15.4 demodulator plugin

This plugin can be used to demodulate 802.15.4 frames, used by networking protocols such as ZigBee, Thread, 6LoWPAN, WirelessHART. More information and user interface description can be found [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/demod802.15.4/readme.md)

## ILS demodulator plugin

This plugin can be used to demodulate ILS (Instrument Landing System) signals used by aircraft to fly precision approaches and auto-lands. More information and user interface description can be found [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/demodils/readme.md)

## Inmarsat C demodulator plugin

This plugin can be used to demodulate Inmarsat C signals. More information and user interface description can be found [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/demodinmarsat/readme.md)

## M17 demod plugin

This plugin demodulates and decodes transmissions made in the [M17 protocol](https://spec.m17project.org/) M17 is a fully Open Source and Open Source audio codec based project (Codec2) for FM based digital voice amateur radio. More information is available [here](https://m17project.org/). The user interface is describled [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/demodm17/readme.md)

## Navtex demod plugin

This plugin demodulates Navtex marine navigational and meteorological warnings and forecasts broadcast worldwide on 518kHz. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/demodnavtex/readme.md)

## NFM demod plugin

This plugin is used to listen to a narrow band FM station such as PMR or Amateur Radio. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/demodnfm/readme.md)

## Noise figure measurement plugin

This plugin can be used to calculate the noise figure (NF) of a receiver (SDR as well as optionally one or more LNAs). It uses the Y-factor method and requires a calibrated noise source. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/noisefigure/readme.md)

## Packet radio demodulator plugin

This plugin can be used to demodulate packet radio (APRS/AX.25) data packets. Received packets can be sent to the APRS Feature for decoding and display. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/demodpacket/readme.md)

## Pager plugin
This plugin can be used to demodulate POCSAG and FLEX pager messages. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/demodpager/readme.md)

## PSK31 demodulator plugin
This plugin can be used to demodulate PSK31 messages. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/demodpsk31/readme.md)

## Radioastronomy plugin

The Radio Astronomy plugin provides a number of tools to help make radio astronomy measurements. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/radioastronomy/readme.md)

## Radio clock plugin
This plugin can be used to demodulate radio clock signals, such as MSF, DCF77, TDF and WWVB. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/radioclock/readme.md)

## Radiosonde demodulator plugin
This plugin can be used to demodulate RS41 radiosonde signals from weather balloons. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/demodradiosonde/readme.md)

## RTTY demodulator plugin
This plugin can be used to demodulate Radioteletype. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/demodrtty/readme.md)

## SELCAL demod plugin

This plugin decodes aviation SELCAL (selective calling) transmissions from HF USB and VHF AM signals. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/demodselcal/readme.md)

## SSB demod plugin

This plugin is used to listen to SSB (possibly DSB) or CW stations such as Amateur Radio. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/demodssb/readme.md)

## WFM demod plugin

It is just the wideband version of the NFM demod plugin. It has no de-emphasis nor possibility of stereo output. If you plan to listen to wideband broadcast FM you should rather use the Broadcast FM demod plugin. The user interface description and more details can be found [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/demodwfm/readme.md)

## Frequency tracker plugin

This plugin can be used to track the center frequency of a carrier. It will try to adjust its center frequency on the carrier center frequency. It is normally used in conjunction with a utility program that monitors the plugin center frequency via reverse API. This utility can then make use of this information to control other plugins or any other purpose. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/freqtracker/readme.md)

## Local sink plugin

This plugin sends I/Q samples from the baseband to a Local Input plugin source in another device set. It is basically the same as the Remote Sink channel plugin but pipes the samples internally instead of sending them over the network. The user interface is described [here](https://github.com/f4exb/sdrangel/tree/master/plugins/channelrx/localsink/readme.md)

## Remote sink plugin

This plugin sends I/Q samples to another SDRangel instance that uses a Remote input sample source plugin to receive the samples. The user interface is described [here](https://github.com/f4exb/sdrangel/tree/master/plugins/channelrx/remotesink/readme.md)

## Remote TCP sink plugin

This plugin sends I/Q samples to another SDRangel instance that uses a Remote TCP input sample source plugin to receive the samples, or to applications that can connect to rtl_tcp. The user interface is described [here](https://github.com/f4exb/sdrangel/tree/master/plugins/channelrx/remotetcpsink/readme.md)

## File sink plugin

This plugin can be used to record channel I/Q data. Its functionality replaces the former I/Q recording from each device user interface. The user interface is described [here](https://github.com/f4exb/sdrangel/tree/master/plugins/channelrx/filesink/readme.md)
## SigMF file sink plugin

This plugin can be used to record channel I/Q data using the SigMF file format. It is only available when compiled from source and with GCC. The user interface is described [here](https://github.com/f4exb/sdrangel/tree/master/plugins/channelrx/sigmffilesink/readme.md)

## UDP sink plugin

This plugin can be used to send samples to a listening application over the network using UDP blocks. For example this can be used to make a connection to GNUradio using its UDP source block. Optionally the audio at 48kHz sample rate can be returned to this plugin to be incorporated in the audio mix. The user interface description and more details can be found [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/udpsink/readme.md)

For an example of usage with `multimon-ng` to decode APRS look at https://github.com/f4exb/sdrangel/issues/25

This is different from the Daemon sink which purpose is to send the full baseband with no further filtering nor decimating.

## VOR receiver

This plugin can be used to demodulate VOR (VHF omnidirectional range) navaids (navigation aids). VORs are radio naviation aids in the VHF 108 - 117.975MHz band commonly used for aircraft navigation. The user interface description and more details can be found [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/demodvor/readme.md)

## WDSP receiver

AM/FM/SSB demodulator based on WDSP library. The user interface description and more details can be found [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/wdsprx/readme.md)

## WEFAX receiver

WEFAX (Weather Fax) demodulator. The user interface description and more details can be found [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channelrx/wefax/readme.md)
