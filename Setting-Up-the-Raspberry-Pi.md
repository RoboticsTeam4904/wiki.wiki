# Setting up the Raspberry Pi
## Time required
20 minutes (ish)

## Materials
* Raspberry Pi
* SD card with a Raspberry Pi operating system on it (probably Raspbian)
* HDMI monitor or projector
* Micro USB power source that can power your Raspberry Pi (check [this] (https://www.raspberrypi.org/learning/hardware-guide/equipment/) link to find a power source)
* Ethernet cable or wifi card
* HDMI cable
* Raspberry Pi Camera
* USB Keyboard and Mouse
* Human

## Setting up the hardware
1. Attach the Raspberry Pi camera to the Raspberry Pi
2. Plug the power source, ethernet cable, HDMI cable, and USB keyboard and mouse into the Pi.
3. Plug the other end of the ethernet cable into an ethernet port.
4. Plug the other end of the HDMI cable into the monitor or projector and turn it on.
5. If things don't start appearing on the monitor, fiddle with the cables (particularly the power source and until it works. It's also possible that the power source doesn't supply enough power.

## Connecting to the pi.
1. Make sure the pi is connected to the internet.
2. Open a command line and run ```ifconfig```.
3. Next to the ```wlan0``` entry, you should find a number that looks like an IP address. It's an IP address.
4. On your own computer, run ```ssh pi@IPADDRESS``` but replace IPADDRESS with the IP address you found in the previous step.
5. Voilà! Now you can run command line commands from your computer on the pi.
