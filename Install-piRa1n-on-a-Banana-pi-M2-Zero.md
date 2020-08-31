# Note: Make an [iCloud/iTunes backup](https://support.apple.com/en-us/HT203977) before using piRa1n, so that you can go back if something goes wrong.

# 1. Install and set up Raspbian

1. Download the [Raspbian image](http://forum.banana-pi.org/t/banana-pi-bpi-m2-zero-new-image-2020-04-10-raspbian-jessie-ap6212-bpi-m2z-sd-emmc-image/10978) and burn it onto your MicroSD Card using [balenaEtcher](https://www.balena.io/etcher/). **This will erase the entire contents of the MicroSD card.**

2. Set up Raspbian\
If you have a monitor, a mouse and a keyboard, connect them to the Pi, plug the MicroSD Card into the Banana Pi M2 Zero 4 and connect it to your power bank. \
Otherwise, follow [this guide](https://www.jamesfmackenzie.com/2017/01/02/raspberry-pi-headless-rasbian-install/) from step 3.
3. The default username and password are: `pi` and `raspberry`. For security purposes, it is recommended to change them.\
Type `sudo raspi-config` and hit enter. Select "Change User Password" and modify the default password.

# 2. Install piRa1n

Copy and paste the following command and press the enter key.\
`curl -sk https://raw.githubusercontent.com/raspberryenvoie/piRa1n/master/install_piRa1n.sh | bash`\
After that, your Pi will reboot.

### 3. [Optional] Install piRa1n-web

piRa1n-web is a web interface that lets you easily control piRa1n.

Only install piRa1n-web if you only use your Pi for jailbreaking, otherwise it could break your current configuration.

Run the following command: `curl -sk https://raw.githubusercontent.com/raspberryenvoie/piRa1n-web/master/install_piRa1n-web.sh | bash`\
You may need to manually add the sudoers lines using `sudo visudo`, if the script fails at this steps.

You're done, you can now jailbreak your device! 🎉\
Your Pi will shutdown after each jailbreak, check out the [configuration page](https://github.com/raspberryenvoie/piRa1n/wiki/Configuration) to change that and to configure other options.
