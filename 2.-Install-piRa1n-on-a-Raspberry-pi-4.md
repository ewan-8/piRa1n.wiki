# Install piRa1n on a Raspberry pi 4
⚠️ Before jailbreaking your device, make an [iCloud/iTunes backup](https://support.apple.com/en-us/HT203977).

## Quick and easy installer for the Raspberry Pi 4 only (recommended)(coming very soon...):
Download [balenaEtcher](https://www.balena.io/etcher/)\
Then, download this file.\
Finally plug your MicroSD Card in your computer, run balenaEtcher, click on "Select Image" and choose the file you've just downloaded, click on "Select target" and select your MicroSD Card and click on "Flash".

You're done!
Now you can jailbreak your device. Note that your Pi will shutdown after each Jailbreak. Check the [configuration page](https://github.com/raspberryenvoie/piRa1n/wiki/Configuration) if you don't want it to shutdown after each Jailbreak.

## Manual Installer:
### 1. Install and set up Raspbian
A. Download the [Raspberry Imager](https://www.raspberrypi.org/downloads/) software and install "Raspbian (other) -> Raspbian Lite" on your MicroSD Card.

B. Set up Raspbian\
If you have a monitor, a mouse and a keyboard: Plug the MicroSD Card in the Raspberry Pi 4 turn it on.\
Optional: Type `sudo raspi-config` and hit enter. Select "Change User Password" and modify the default password.

Else: Follow [this guide](https://www.jamesfmackenzie.com/2017/01/02/raspberry-pi-headless-rasbian-install/) from step 3. 
Optional: Type `sudo raspi-config` and hit enter. Select "Change User Password" and modify the default password.

### 2. Install piRa1n
Copy and paste the following command and press the enter key.\
`cd $HOME/ && git clone https://github.com/raspberryenvoie/piRa1n.git && cd piRa1n && sudo chmod +x install_piRa1n.sh && ./install_piRa1n.sh`

Now you can jailbreak your device. Note that your Pi will shutdown after each Jailbreak. Check the [configuration page](https://github.com/raspberryenvoie/piRa1n/wiki/Configuration) if you don't want it to shutdown after each Jailbreak.
