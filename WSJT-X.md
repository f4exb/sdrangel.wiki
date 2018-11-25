This page explains how to connect SDRangel to WSJT-X through audio. For the moment it will cover only the receiving side. It assumes a Linux environment.

On SDRangel you will use a SSB demodulator. You have to select the audio by right clicking on the audio mute button:

You have to select the device that corresponds to the system device (the one with "S" in the first column):

Here it is <code>alsa-output.pci-0000_00_1f.3.analog-stereo</code> with pulseaudio you can access the corresponding "monitor" device that can act as an input device and receives a copy of the audio samples. This is what you select in the WSJT-X preferences:

This is a screenshot of SDRangel and WSJT-X working together in FT-8 mode on 80m:

 