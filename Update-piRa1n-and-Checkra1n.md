# Note: Updating piRa1n also updates Checkra1n.

# Update from the version 3 and above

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

### 2. Update

#### If you've used piRa1n-OS (the quick installer) or you've installed piRa1n-web

1. Type the hostname of your Pi (something like raspberrypi.local) or [its IP address](https://howchoo.com/g/mjk3m2e2njy/find-your-raspberry-pis-ip-address) in a browser.
2. If a new update is available, you will see a button that asks you to update piRa1n. Please Don't shut down the Pi until the updates are installed.

#### If you've used the manual installer and piRa1n-web isn't installed

Run this command: `curl -sk https://raw.githubusercontent.com/raspberryenvoie/piRa1n/master/update.sh | sudo sh`

# Update from the version 1 or 2 of piRa1n

Follow **all** the installation steps for your board.
