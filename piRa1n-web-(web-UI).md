# Accessing piRa1n-web
Connect your Pi to the internet using an Ethernet cable.
<details>
<summary>Or using WI-FI</summary>
1. Plug the MicroSD card into your computer and create a file named `wpa_supplicant.conf` in the `boot` partition with this content:

```
country=your_country
update_config=1
ctrl_interface=/var/run/wpa_supplicant

network={
 scan_ssid=1
 ssid="name_of_your_wifi_hotspot"
 psk="wifi_password"
}
```

2. Fill `name_of_your_wifi_hotspot` and `wifi_password` with your info and replace `your_country` with [your country code](https://en.wikipedia.org/wiki/ISO_3166-1#Current_codes) (e.g. `fr` for France)
</details>

Find the [IP address](https://howchoo.com/g/mjk3m2e2njy/find-your-raspberry-pis-ip-address) or hostname (e.g. `raspberrypi.local`) of your Pi and type it in a browser.

You can now access the web interface! 🎉 There are multiple features you can easily activate with by pressing buttons.

**Tip**: If you want to access this web interface when you are not at home, you can connect your Pi to the Wi-Fi hotspot of your iPhone.


# List of all features
- **Auto recovery mode**: Puts the iDevice in recovery mode as soon as it's connected to the Pi. (Broken on iOS 14.5 and up)
- **Auto shutdown**: Shut downs the Pi after each Jailbreak.
- **Safe mode**: Boots the iDevice without loading tweaks in order to remove the problematic one.
- **Verbose boot**: Lets you see a bunch of text detailing what happens during the boot process.
- **Shut down the Pi**: Self explanatory :)
- **Install odysseyra1n**: lets you install on a checkra1ned device:
  - libhooker, a substrate/substitute alternative built from the ground up by Coolstar with speed and stability in mind,
  - Procursus, an open source and modern bootstrap that aims to provide a large set of consistently up-to-date tools and
  - Sileo instead of aging Cydia.
- **Enter recovery mode**: Useful for A11 chips that don't really like the auto recovery mode setting.
- **Exit recovery mode**: This is useful if you iDevice is stuck in recovery mode.
- **View the log**: Lets you see jailbreak and update logs (useful to troubleshoot)
