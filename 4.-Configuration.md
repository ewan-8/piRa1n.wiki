# Configuration
## If you used the quick and easy installer (piRa1n OS)
Connect your Pi to the Internet with an Ethernet cable.\
You can also configure the Wi-fi connection:\
Plug your MicroSD card into your computer and create a file named `wpa_supplicant.conf` with this content:\
```
country=your_country
update_config=1
ctrl_interface=/var/run/wpa_supplicant

network={
 scan_ssid=1
 ssid="name_of_your_wifi_hotspot"
 psk="password"
}
```
Replace `your_country` with your country code (e.g. fr for France), name_of_your_wifi_hotspot and password.\
[Find the IP address](https://howchoo.com/g/mjk3m2e2njy/find-your-raspberry-pis-ip-address) of your Pi and connect to it through [SSH](https://www.howtogeek.com/311287/how-to-connect-to-an-ssh-server-from-windows-macos-or-linux/).

Optional: Type `sudo raspi-config` and hit enter. Select "Change User Password" and modify the default password.

## How to update Checkra1n?
If your piRa1n box is connected to the Internet and a new version of Checkra1n is available, you can install it by executing this command:
`cd $HOME/piRa1n && ./update_checkra1n.sh`

## Don't want the Pi to shutdown after each Jailbreak? (useful if you need to keep the Pi always on or if you have to jailbreak multiple devices)
piRa1n will automatically restart after each Jailbreak and won't shutdown the Pi. Run this command: `cd $HOME/piRa1n && ./piRa1n_no_automatic_shutdown.sh`.

If you want to restore the default behavior (automatically shutdown the Pi after each Jailbreak): `cd $HOME/piRa1n && ./piRa1n_automatic_shutdown.sh`.

## Boot in safe mode
Type in the terminal (Your Pi will shutdown after booting your iDevice in safe mode.): `cd $HOME/piRa1n && ./piRa1n_safe_mode.sh`\
Now jailbreak your Device and that's it!

If you don't want to boot in safe mode anymore:\
piRa1n will automatically restart after each Jailbreak and won't shutdown the Pi. Run this command: `cd $HOME/piRa1n && ./piRa1n_no_automatic_shutdown.sh`.\
or\
If you want to restore the default behavior (automatically shutdown the Pi after each Jailbreak): `cd $HOME/piRa1n && ./piRa1n_automatic_shutdown.sh`.

## Uninstall piRa1n
Execute this command: `cd $HOME/piRa1n && ./uninstall_piRa1n.sh`