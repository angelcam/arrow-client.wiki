Along with other devices, we also have a package for Ubiquiti EdgeRouter X devices. Currently, we support mips and mipsel architectures, 64bit variants are not supported.

Follow these instructions to turn your EdgeRouter X into an AngelBox:

1. Connect to your device via SSH.
2. Type the following commands to install the package:
```
sudo apt-key adv --keyserver hkp://keys.gnupg.net --recv-keys 7FBFBC65
sudo sh -c 'echo "deb http://apt.angelcam.com/edgeos-wheezy/ stable main" > /etc/apt/sources.list.d/arrow.list'
sudo apt-get update
sudo apt-get install arrow-client
```
3. Log in to the web interface of your device.
4. Switch to the tab "Wizards".
5. Open "Angelcam Cloud" in the left menu.
6. Click on the link "Connect cameras to Angelcam Cloud".
7. After logging in into your Angelcam account, you will be able to select cameras from your local network and add them into your Angelcam dashboard.