# Setup

Setting up the SD Card:
[Nvidia Jetson Developer Kit User Guide](https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit)

## Linux
1. Download the Jetson Nano Developer Kit SD Card Image.
2. Connect the micro sd card to your computer.
* Determine the name of the connected card from ```lsblk```.
* It should be just named something like "sda".
3. Flash the card Image to your SD Card.
```
/usr/bin/unzip -p <location of downloaded sd card image> | sudo /bin/dd of=<location of sd card> bs=1M status=progress
```

Example:
```
/usr/bin/unzip -p ~/Downloads/jetson-nano-jp641-sd-card-image.zip | sudo /bin/dd of=/dev/sda bs=1M status=progress
```

# Other
Getting Audio Device working.

```
sudo apt install alsa-utils sox
```




```
sudo apt-get install git python3-pip python3-smbus i2c-tools
```