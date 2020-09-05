# If piRa1n-OS or piRa1n-web is installed

### 1. Connect your Pi to the internet

Connect your Pi to the internet with an Ethernet cable or using WI-FI.

#### Using WI-FI

1. Plug the MicroSD card into your computer and create a file named `wpa_supplicant.conf` in the `boot` partition with this content:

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
2. Replace `your_country` with your country code (e.g. fr for France), `name_of_your_wifi_hotspot` and `password`.\
See [Wikipedia](https://en.wikipedia.org/wiki/ISO_3166-1#Current_codes) for a list of 2 letter ISO 3166-1 country codes.

Tip: If you want to access this web interface when you are not at home, you can connect your Pi to the Wi-Fi hotspot of your iPhone.

# If you've used the manual installer and piRa1n-web isn't installed

### Run the config script

`/home/pi/piRa1n/config.sh`

### Uninstall piRa1n

Execute this command: `cd /home/pi/piRa1n && ./uninstall_piRa1n.sh && cd /home/pi/`

# Explanation of each option
### Auto recovery
Puts the iDevice in recovery mode as soon as it's connected to the Pi.

### Auto shutdown
Shut downs the Pi after each Jailbreak.

### Safe mode
Boots the iDevice without loading tweaks in order to remove the problematic one.

### Verbose boot
Lets you see a bunch of text detailing what happens during the boot process.

### Install Odysseyra1n
Check out [this page](https://github.com/raspberryenvoie/piRa1n/wiki/%5BOptional%5D-Install-Odysseyra1n).
