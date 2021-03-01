Welcome to the Pi-Cluster wiki!

Documenting my experience setting up a kubernetes cluster on a set of RaspberryPi 4 model Bs (4Gb)

Setting up the Pis

Follow the instructions on this page to get Talos setup on your Pi: https://www.talos.dev/docs/v0.8/single-board-computers/rpi_4/
I'm doing this on a Fedora laptop, don't forget to run the commands under sudo where required

sudo fdisk -l to locate the SD card when instered in your machine, will be something like /dev/sdX

need to install bsdtar

Instructions to update eeprom didn't work, possibly due to a bsdtar package issue. To update the eeprom to the latest version I booted the pi from a standard raspbian distrobution and ssh'd into it. From there I ran:

sudo apt update
sudo apt upgrade
sudo rpi-eeprom-update -a
sudo reboot

Now move onto the downloading the image step at: https://www.talos.dev/docs/v0.8/single-board-computers/rpi_4/