# 1. Install and set up Armbian

1. Download the [Armbian Server](https://www.armbian.com/bananapi-m2-zero/)
2. Follow the instructions in the `How to start with Armbian` section at the bottom of the page

# 2. Install piRa1n
Copy and paste the following command and press the enter key.\
`curl -sk https://raw.githubusercontent.com/raspberryenvoie/piRa1n/master/install_piRa1n.sh | sudo bash`

# 3. [Optional] Install piRa1n-web
<details>
<summary>What's piRa1n-web</summary>
piRa1n-web is a web interface which lets you easily control piRa1n.
</details>

**Installing piRa1n-web will delete the whole contents of `/var/www/html/` so don't install it if you have some important files in that directory.**

After installing piRa1n, it will ask you if you want to install piRa1n-web too.\
If you forgot to say yes or you wanted to install it later, run the following command: `sudo /home/pi/piRa1n/piRa1n -i`

You're done, you can now jailbreak your device! 🎉
