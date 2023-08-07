# Intro

In the reboot of 2023-05, I found that the easiest way to run the app was on a physical android device.

On 2023-05-12 (a Friday) I had built and run the first successful local deployment of this app. Using RPi-Communication running on RPI connected to a series XM as the target device. I initiated a successful bluetooth connection with the app running on the Nexus 5X. EEPROM was read as part of that initial handshake. I had received an "Error reading spectrum" when attempting the acquire button.

On 2023-05-14 (Monday) when I tried it again, I had errors coming from RPi-Communication. I thought there was something wrong with the eth0 network adapter or some errant Linux network service-- turns out it is working just as before. The RPi-Communication error can be ignored. Using the connected Output console in Visual Studio 2022, I ran the acquire command again hoping to see a series of log statements that would tell me why it failed. On Monday attempts to read succeeded. Still not sure why it failed on Friday.

This page is not a complete documentation of spinning up mobile development, see SD COMMON > Software > Mobile for that. Instead this is a basic account of development where day 0 is the day of the first on-device run. Here I will begin to plan for continued development.

## User Interface

* The keyboard is difficult to dismiss
* The app currently has a blank splash screen
* The LOG textbox is writable (it should be readonly)
* The keyboard tries to pop up when hitting buttons sometimes

## Spectrum Acquisition

* On success, spectrum acquisition is pretty far from realtime
* On fail, the error message does not provide info about the type of failure

Probably the most important aspect is the time to acquire-- since the user interface issues with the buttons are only present because we need buttons in the first place to delegate the non-realtime reads. This seems to be an issue of communication specification. The characteristic endpoint requires many messages to be sent for a single spectrum. So I can look into RPi-Communication for alternative endpoints-- or I can look for a unifying spec.

## Schematic 

![Android-Mobile-Schematic](https://github.com/WasatchPhotonics/EnlightenMobile/assets/124081765/e9dbfcda-e78b-4833-b9b0-f7accc645715)
