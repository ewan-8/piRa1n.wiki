# Note: Make an [iCloud/iTunes backup](https://support.apple.com/en-us/HT203977) before using piRa1n, so that you can go back if something goes wrong.

# Quick installer for the Raspberry Pi 4 only (recommended)

The quick installer, piRa1n-OS, is an OS based on Raspberry Pi OS with piRa1n and piRa1n-web preinstalled

1. Download the latest version of [piRa1n-OS](https://github.com/raspberryenvoie/piRa1n-OS/releases).
1. Then, download [balenaEtcher](https://www.balena.io/etcher/).
3. Finally plug your MicroSD Card into your computer, run balenaEtcher, click on "Select Image" and choose the file you've just downloaded, click on "Select target" and select your MicroSD Card and click on "Flash". **This will erase the entire contents of the MicroSD card.**

Note: The default username and password of piRa1n-OS are `pi` and `jailbreak`.

You're done, you can now jailbreak your device! 🎉\
Your Pi will shutdown after each jailbreak, check out the [configuration page](https://github.com/raspberryenvoie/piRa1n/wiki/Configuration) to change that and to configure other options.

# Manual installation

### 1. Install and set up Raspberry Pi OS

1. Download the [Raspberry Imager](https://www.raspberrypi.org/downloads/) software and install `Raspberry Pi OS (other) -> Raspberry Pi OS Lite (32 bit)` onto your MicroSD Card. **This will erase the entire contents of the MicroSD card.**
2. Set up Raspberry Pi OS\
If you have a monitor, a mouse and a keyboard, connect them to the Pi, plug the MicroSD Card into the Raspberry Pi 4 and connect it to your power bank. \
Otherwise, follow [this guide](https://www.jamesfmackenzie.com/2017/01/02/raspberry-pi-headless-rasbian-install/) from step 3.
3. The default username and password are: `pi` and `raspberry`. For security purposes, it is recommended to change them.\
Type `sudo raspi-config` and hit enter. Select "Change User Password" and modify the default password.

### 2. Install piRa1n

Copy and paste the following command and press the enter key.\
`curl -sk https://raw.githubusercontent.com/raspberryenvoie/piRa1n/master/install_piRa1n.sh | bash`\
After that, your Pi will reboot.

### 3. [Optional] Install piRa1n-web
piRa1n-web is a web interface that lets you easily control piRa1n.

Only install piRa1n-web if you only use your Pi for jailbreaking, otherwise it could break your current configuration.

Run the following command: `curl -sk https://raw.githubusercontent.com/raspberryenvoie/piRa1n-web/master/install_piRa1n-web.sh | bash`

You're done, you can now jailbreak your device! 🎉\
Your Pi will shutdown after each jailbreak, check out the [configuration page](https://github.com/raspberryenvoie/piRa1n/wiki/Configuration) to change that and to configure other options.
