# Introduction
The problem with controlling Velux roller shutters and blinds, but also their windows is that they use a proprietary RF-protocol called io-homecontrol (http://www.io-homecontrol.com). You can buy a box called the KLF-200 that can be used to control velux appliances via an API over wifi but it's quite expensive.

But I've found a cheaper way in a blog post by Eric Grasland, http://egrasland.blogspot.be/2014/01/control-your-velux-roller-shutter-with.html. I took his hardware setup and python scripts to create my own mix.

# Hardware
## Raspberry Pi
This is the computer that runs my HomeAutomation software, I bought a Raspberry Pi 3 Model B.  
Go to https://www.raspberrypi.org/ for more information.

![Raspberry Pi 3 Model B](https://www.raspberrypi.org/app/uploads/2017/05/Raspberry-Pi-3-462x322.jpg)

## Relay board
Next up is a relay board. With relays you can open and close circuits, those circuits can have an other electric tension supply than the device that controls the relay. I bought a relay board from [WaveShare](https://www.waveshare.com/rpi-relay-board.htm), the advantage of this one is that it fit's perfectly on the GPIO pins and saves some wiring.

![RPi Relay Board](https://www.waveshare.com/media/catalog/product/cache/1/image/560x560/9df78eab33525d08d6e5fb8d27136e95/r/p/rpi-relay-board-3.jpg)

On the WaveShare site there is also wiki page that contains all information needed to use the relay board. See https://www.waveshare.com/wiki/RPi_Relay_Board.

# Software
## Windows 10 IoT Core
As operating system I'll use Windows 10 IoT Core. Microsoft has a very nice site that helps you with the installation of Windows 10 IoT Core on several devices. Go have a look at it https://developer.microsoft.com/en-us/windows/iot/getstarted.