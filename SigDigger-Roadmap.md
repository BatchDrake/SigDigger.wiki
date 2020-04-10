# Roadmap for version 0.1
SigDigger 0.1 must be the first usable release of SigDigger, aimed at productive work and with the goal of being included in official GNU/Linux distribution repositories. The roadmap for version 0.1 boils down to closing the following issues:

## Features
* [Redistributable .dmg files for MacOS X ](https://github.com/BatchDrake/SigDigger/issues/30) [with working audio support](https://github.com/BatchDrake/SigDigger/issues/29).
* [Panoramic spectrum view](https://github.com/BatchDrake/SigDigger/issues/32). ✔️
* General UI artwork and icon set by Shiki Owo.
* Bandplan configuration. ✔️
* [Save demodulated audio to file](https://github.com/BatchDrake/SigDigger/issues/43). ✔️
* [Autodetect sample rate of I/Q files.](https://github.com/BatchDrake/SigDigger/issues/36) ✔️
* [Zoom / scrollbars in SymView.](https://github.com/BatchDrake/SigDigger/issues/34) ✔️
* [Time-domain view.](https://github.com/BatchDrake/SigDigger/issues/24) ✔️
* [Save SymView as picture data.](https://github.com/BatchDrake/SigDigger/issues/38) ✔️
* [Various](https://github.com/BatchDrake/SigDigger/issues/47)  [UX improvements](https://github.com/BatchDrake/SigDigger/issues/46) ✔️
* [Predefined SDR settings.](https://github.com/BatchDrake/SigDigger/issues/45) ✔️
* Port the AudioPlayback implementation to portaudio, so it also runs on macOS ✔️

## Bugfixes
* [Fix slow audio response to demod.](https://github.com/BatchDrake/SigDigger/issues/42) ✔️
* [Fix inspector channel properties](https://github.com/BatchDrake/SigDigger/issues/31) 
* [Turn gains into real numbers.](https://github.com/BatchDrake/SigDigger/issues/16) ✔️
* Fix annoying analyzer error when central frequency is out of bounds. ✔️

## Experimental features
* Codec controls?
* [TLE-based Doppler correction.](https://github.com/BatchDrake/SigDigger/issues/41) 

## Nice to have features
This section contains features that are essential to have in the app, but not a first priority to add in the 0.1 release:
* Add the package to [Homebrew](https://brew.sh) so macOS users can easily install it without the need for downloading the image. Should investigate to see how easy and straightforward it is for GUI apps.
* Add audio redirect so the sound can be forwarded to a virtual sound card, so digital mode decoding is possible (via other decoder apps)


# Roadmap + ideas for future
* Having a squelch-controlled recording option, so users can record portions of the spectrum, only when a signal is present. This may need a proprietary file format, as this is different than a regular I/Q recording, because there need to be timestamps included in the recordings, to be able to distinguish the recording sections. I think generally it's good to have 2 options for our current I/Q recorder as well. One simple, and one with timestamps. We can get ideas from the file format of WinRadio Excalibur, Elad FDM-S2 and Perseus SDR.
* Currently we only use the default audio output device. In future releases, it would be more preferable to show a list of existing output devices and let the user choose it. It actually solves the 2nd item from nice-to-have features (audio redirect)