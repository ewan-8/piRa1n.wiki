# No Checkra1n app after jailbreaking
Boot in verbose and safe mode. Read to [configuration page](https://github.com/raspberryenvoie/piRa1n/wiki/5.-Configuration) to know how to enable these options.

# piRa1n on a Banana pi M2 Zero
Try to run this command: `sudo systemctl stop hciuart && sudo systemctl disable hciuart`\
Note this command will disable the Bluetooth on your Banana pi M2 Zero.

# Reinstalling piRa1n can sometimes solve your issue
If you used piRa1n-OS:\
Download and burn again piRa1n-OS on your MicroSD card.

If you used the manual installer:\
Run this command: `rm -rf /home/pi/piRa1n/ && curl -sk https://raw.githubusercontent.com/raspberryenvoie/piRa1n/master/install_piRa1n.sh | bash`

# iDevice doesn't go automatically into recovery mode even if "Auto recovery" is enabled and everything is up to date
Unlock your iDevice, unplug and replug it.

# iDevice stuck in recovery mode
Plug your iDevice to the Pi,\
if piRa1n-web or piRa1n-OS is installed, [go to the web interface](https://github.com/raspberryenvoie/piRa1n/wiki/5.-Configuration) and select exit recovery mode,\
otherwise, run this command: `/home/pi/piRa1n/exit_recovery_mode.sh`.

# [DM on Reddit](https://www.reddit.com/user/raspberryenvoie)

# Open an issue [here](https://github.com/raspberryenvoie/piRa1n/issues/new)