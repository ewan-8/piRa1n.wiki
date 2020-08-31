# No Checkra1n app after jailbreaking
Boot in verbose and safe mode.\
Read to [configuration page](https://github.com/raspberryenvoie/piRa1n/wiki/Configuration) to know how to enable these options.

# piRa1n on a Banana pi M2 Zero isn't working
Try to run this command: `sudo systemctl stop hciuart && sudo systemctl disable hciuart`\
Note: This command will disable the Bluetooth on your Banana pi M2 Zero.

# Reinstalling piRa1n can sometimes solve your issue
If you used piRa1n-OS:\
Download and burn again piRa1n-OS on your MicroSD card.

If you used the manual installer:\
Run this command: `rm -rf /home/pi/piRa1n/ && curl -sk https://raw.githubusercontent.com/raspberryenvoie/piRa1n/master/install_piRa1n.sh | bash`

# My device doesn't automatically go into recovery mode even if "Auto recovery mode" is enabled and everything is up to date
Unlock your iDevice, unplug and replug it.

# My device is stuck in recovery mode
First, plug your iDevice to the Pi.

If you've used piRa1n-OS (the quick installer) or you've installed piRa1n-web, [go to the web interface](https://github.com/raspberryenvoie/piRa1n/wiki/Configuration) and select exit recovery mode.

If you've used the manual installer and piRa1n-web isn't installed, run this command: `/home/pi/piRa1n/exit_recovery_mode.sh`.

# If these workarounds don't work for you, file an issue [here](https://github.com/raspberryenvoie/piRa1n/issues/new) or [DM on Reddit](https://www.reddit.com/user/raspberryenvoie)
