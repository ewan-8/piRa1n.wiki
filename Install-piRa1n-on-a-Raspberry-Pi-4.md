# Quick installer (recommended)

The quick installer, piRa1n-OS, is an OS based on Raspberry Pi OS with piRa1n and piRa1n-web preinstalled

1. Download the latest version of [piRa1n-OS](https://github.com/raspberryenvoie/piRa1n-OS/releases).
1. Then, download [balenaEtcher](https://www.balena.io/etcher/).
3. Finally plug your MicroSD Card into your computer, run balenaEtcher, click on "Select Image" and choose the file you've just downloaded. Afterwards click on "Select target", select your MicroSD Card and click on "Flash". **This will erase the entire contents of the MicroSD card.**

Note: The default username and password of piRa1n-OS are `pi` and `jailbreak`. It is highly recommended to change the password if you've enabled SSH.

You're done, you can now jailbreak your device! 🎉

# Manual installation

### 1. Install and set up Raspberry Pi OS

1. Download the [Raspberry Imager](https://www.raspberrypi.org/downloads/) software and install `Raspberry Pi OS (other) -> Raspberry Pi OS Lite (32 bit)` onto your MicroSD Card. **This will erase the entire contents of the MicroSD card.**
2. Set up Raspberry Pi OS\
If you have a monitor, a mouse and a keyboard, connect them to the Pi, plug the MicroSD Card into the Raspberry Pi 4 and connect it to your power bank. \
Otherwise, follow [this guide](https://www.jamesfmackenzie.com/2017/01/02/raspberry-pi-headless-rasbian-install/) from step 3.
3. The default username and password are: `pi` and `raspberry`. For security purposes, it is recommended to change the password.\
Type `sudo raspi-config` and hit enter. Select `Change User Password` and modify the default password.

### 2. Install piRa1n
Copy and paste the following command and press the enter key.\
`curl -sk https://raw.githubusercontent.com/raspberryenvoie/piRa1n/master/install_piRa1n.sh | sudo bash`

### 3. [Optional] Install piRa1n-web
piRa1n-web is a web interface which lets you easily control piRa1n. You can see what it looks like <a href="https://github.com/raspberryenvoie/piRa1n-web">here</a>.

**Installing piRa1n-web will delete the whole contents of `/var/www/html/` so don't install it if you have some important files in that directory.**

To install piRa1n-web run: `sudo /home/pi/piRa1n/piRa1n -i` or `curl -Lsk https://raw.githubusercontent.com/raspberryenvoie/piRa1n-web/master/install_piRa1n-web.sh | sudo bash`

You're done, you can now jailbreak your device! 🎉
