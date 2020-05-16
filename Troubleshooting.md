# Troubleshooting
## Having issues? Try to reinstall piRa1n
Run this command: `rm -rf $HOME/piRa1n/ && cd $HOME/ && git clone https://github.com/raspberryenvoie/piRa1n.git && cd piRa1n && sudo chmod +x install_piRa1n.sh && ./install_piRa1n.sh`

## Having issues while using piRa1n on a Banana pi M2 Zero
Try to run this command: `sudo systemctl stop hciuart && sudo systemctl disable hciuart`\
Note this command will disable the Bluetooth on your Banana pi M2 Zero.

## Check [this post on reddit](https://www.reddit.com/r/jailbreak/comments/g7sj3d/release_pira1n_easily_turn_a_raspberry_pi_into_a/), someone might have the same issue as you

## Open an Issue [here](https://github.com/raspberryenvoie/piRa1n/issues/new)