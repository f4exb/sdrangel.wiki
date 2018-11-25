This page explains how to connect SDRangel to WSJT-X through audio. For the moment it will cover only the receiving side. It assumes a Linux environment.

On SDRangel you will use a SSB demodulator. You have to select the audio by right clicking on the audio mute button:

[[/images/audio/wsjtx_audio_1.png|SSB setup]]

You have to select the device that corresponds to the system device (the one with "S" in the first column):

[[/images/audio/wsjtx_audio_2.png|Audio select]]

Here it is <code>alsa-output.pci-0000_00_1f.3.analog-stereo</code> with pulseaudio you can access the corresponding "monitor" device that can act as an input device and receives a copy of the audio samples. This is what you select in the WSJT-X preferences:

[[/images/audio/wsjtx_audio_3.png|WSJT-X setup]]

This is a screenshot of SDRangel and WSJT-X working together in FT-8 mode on 80m:

[[/images/audio/wsjtx_audio_4.png|Final picture]]
 
