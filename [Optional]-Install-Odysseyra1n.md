# First of all [update piRa1n](https://github.com/raspberryenvoie/piRa1n/wiki/Update-piRa1n-and-Checkra1n).

# What's Odysseyra1n?

Odysseyra1n lets you install on a checkra1ned device
- libhooker, a substrate/substitute alternative built from the ground up by Coolstar with speed and stability in mind,
- Procursus, an open source and modern bootstrap that aims to provide a large set of consistently up-to-date tools and
- Sileo instead of aging Cydia.

# If you've used piRa1n-OS (the quick installer) or you've installed piRa1n-web

[Go to the web interface](https://github.com/raspberryenvoie/piRa1n/wiki/Configuration) and follow the instructions to install Odysseyra1n.

# If you've used the manual installer and piRa1n-web isn't installed

1. Restore rootfs
2. Jailbreak with Checkra1n but don't install Cydia
3. Connect your iDevice to the Pi
4. Run this command: `/home/pi/piRa1n/odysseyra1n.sh`
5. Once Sileo is installed, open it, do all the updates and install the libhooker package.
6. Re-jailbreak.

The piRa1n service has been stopped, type `sudo systemctl start piRa1n.service` to restart it.

**OpenSSH is installed by default. Please change the root password to prevent the possibility of unsavory people remotely logging into your device using the default password.**

Note: You don’t have to reinstall Odysseyra1n after each reboot, just re-jailbreak using Checkra1n.
