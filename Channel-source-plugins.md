# Channel source plugins

By "source" this means that the plugin can be used as a source of audio (media in general) or display (i.e. analyzer). That is they live on the reception side. They work on the data received in a "channel" that is a piece of spectrum carved into the spectrum received from the input plugin.

One nice thing about this approach is that any number of different channels can be accommodated within the reception spectrum. Of course your computer hardware will set the limit.

The plugins documented here are:

## NFM demod plugin

This plugin is used to listen to a narrow band FM station such as PMR or Amateur Radio. The user interface is described [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channel/demodnfm/readme.md)

## DSD (Digital Speech Decoder) demod plugin

This plugin is used to listen to digital voice transmissions. At present it covers the following digital speech formats:

  - DMR/MOTOTRBO
  - D-Star

More information and user interface description can be found [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channel/demoddsd/readme.md)

## UDP source plugin

This plugin can be used to send samples to a listening application over the network using UDP blocks. For example this can be used to make a connection to GNUradio using its UDP source block. Optionally the audio at 48kHz sample rate can be returned to this plugin to be incorporated in the audio mix. The user interface description and more details can be found [here](https://github.com/f4exb/sdrangel/blob/master/plugins/channel/udpsrc/readme.md)