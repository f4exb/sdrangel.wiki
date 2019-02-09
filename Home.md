## Brief introduction

SDRangel uses [sample source plugins](/f4exb/sdrangel/wiki/Sample-source-plugins) to collect I/Q samples from a hardware device. Then in the passband returned possibly decimated one or more [channel Rx plugins](/f4exb/sdrangel/wiki/Channel-Rx-plugins) can be used to demodulate, decode or analyze some part of this spectrum.

Conversely SDRangel uses [sample sink plugins](/f4exb/sdrangel/wiki/Sample-sink-plugins) to send I/Q samples to a hardware device. One or more [channel Tx plugins](/f4exb/sdrangel/wiki/Channel-Tx-plugins) can be used to produce modulated samples that are mixed into a transmission passband with possible subsequent interpolation before being sent to the device or written to file.

You can check out the [discussion group](https://groups.io/g/sdrangel)

Some pictures and videos can be found [here](https://github.com/f4exb/sdrangel/wiki/SDRangel-pictures-and-videos)

The Main Window interface is described [here](https://github.com/f4exb/sdrangel/blob/master/sdrgui/readme.md)
