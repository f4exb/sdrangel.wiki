# Decoding Morse code from audio with MorseAngel

Any channel plugin supporting audio can be used but most probably the SSB demodulator is going to be used for true CW (on-off keying).  Decoding from audio can be performed using the [MorseAngel](https://github.com/f4exb/morseangel) companion software that is based on Morse code recognition from audio using a Deep Neural Network. Please check the readme of the MorseAngel project for details on its usage.

Connection with SDRangel is done simply through the audio device. If you do not want to use the audio mix because there is something else going on there you can create a virtual audio device and use it as the audio output device (check the plugin documentation for details). It is recommended to use a 8 kHz (8000 S/s) sample rate. Details on how to create a virtual audio device and use it in another software is covered in the [WSJT-X Wiki](https://github.com/f4exb/sdrangel/wiki/WSJT-X). Things work similarly for any external program piping audio from SDRangel.

MorseAngel will tune on the signal with highest power peak so make sure you filter the signal of interest correctly in SDRangel.