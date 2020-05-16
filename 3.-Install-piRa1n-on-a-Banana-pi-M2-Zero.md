# Install piRa1n on a Banana pi M2 Zero
⚠️ Before jailbreaking your device, make an [iCloud/iTunes backup](https://support.apple.com/en-us/HT203977).

## 1. Install and set up Raspbian
For the Banana pi M2 Zero: Download the [Raspbian image](http://forum.banana-pi.org/t/banana-pi-bpi-m2-zero-new-image-2020-04-10-raspbian-jessie-ap6212-bpi-m2z-sd-emmc-image/10978) and burn it on your MicroSD Card using [balenaEtcher](https://www.balena.io/etcher/).

If you have a monitor, a mouse and a keyboard: Plug the MicroSD Card in the Banana pi M2 Zero and turn it on. Connect them to the it and configure the OS with the instructions displayed on the screen.

Else: Configure the OS with [this guide](https://www.jamesfmackenzie.com/2017/01/02/raspberry-pi-headless-rasbian-install/) from step 3 (Don't forget to change the password).

## 2. Install piRa1n
Copy and paste the following command into the terminal application and press the enter key.\
`cd $HOME/ && git clone https://github.com/raspberryenvoie/piRa1n.git && cd piRa1n && sudo chmod +x install_piRa1n.sh && ./install_piRa1n.sh`

Now you can jailbreak your device. Note that your Pi will shutdown after each Jailbreak. Check the [configuration page](https://github.com/raspberryenvoie/piRa1n/wiki/Configuration) if you don't want it to shutdown after each Jailbreak.