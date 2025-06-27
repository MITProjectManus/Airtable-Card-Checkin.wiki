## Raspberry Pi Initial Setup


1. Download Raspberry Pi OS per official instructions and flash to microSD card
  * [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
  * We just use the official Raspberry Pi Imager tool but if you have a different / better way to manage and deploy a fleet of Pis, feel free to use that instead
  * Select the current **RASPBERRY PI OS (64-BIT)** as your operating system to image (`Bookworm` as of this writing)
  * Make sure not to select a LITE version of the OS, as you will need a GUI on your Pi
  * Remember that you can pre-configure a user account and network access before creating your image
    * On the screen in Raspberry Pi Imager where you select the device, operating system, and storage, press `CTRL-SHIFT-X` (`CMD-SHIFT-X` on macOS) to open the image customization dialog
    * Configure wireless LAN settings, user account settings, and SSH access here
    * The configuration will be applied during the initial boot of the Raspberry Pi

2. Insert the microSD card into the Pi and connect power
  * You'll want a display, mouse, and keyboard connected at this point


## Installing Support Software

## Installing Airtable-Card-Checkin

## Creating Launch Scripts

## Configuring Auto-launch

## Managing a Fleet of Pis