# 1. Install and set up Armbian

1. Download [Armbian Server](https://www.armbian.com/bananapi-m2-zero/)
2. Follow the instructions in the `How to start with Armbian` section at the bottom of the page [here](https://www.armbian.com/).

# 2. Install piRa1n
Copy and paste the following command and press the enter key.\
`curl -sk https://raw.githubusercontent.com/raspberryenvoie/piRa1n/master/install_piRa1n.sh | sudo bash`

# 3. [Optional] Install piRa1n-web
<details>
<summary>What's piRa1n-web</summary>
piRa1n-web is a web interface which lets you easily control piRa1n. You can see what it looks like <a href="https://github.com/raspberryenvoie/piRa1n-web">here</a>.
</details>

**Installing piRa1n-web will delete the whole contents of `/var/www/html/` so don't install it if you have some important files in that directory.**

To install piRa1n-web run: `sudo /home/pi/piRa1n/piRa1n -i` or `curl -Lsk https://raw.githubusercontent.com/raspberryenvoie/piRa1n-web/master/install_piRa1n-web.sh | sudo bash`

You're done, you can now jailbreak your device! 🎉
