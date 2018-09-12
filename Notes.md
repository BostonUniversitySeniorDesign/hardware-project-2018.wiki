
## Connect to Pi

SSH is universally used to remotely access embedded computers.
[Enable SSH server](https://www.raspberrypi.org/documentation/remote-access/ssh/)
on the Pi by putting an empty file named `ssh` into SD card `/boot` partition.

You can connect to the Raspberry Pi running Raspbian in several ways, including:
* [SSH over micro-USB](https://learn.adafruit.com/turning-your-raspberry-pi-zero-into-a-usb-gadget/ethernet-gadget)
* micro-USB to Ethernet adapter (provided by you)

You also have the option of using an HDMI cable (provided by you) to connect the Pi to an HDMI monitor for initial setup.
However we expect by project completion that the team has made the Pi boot and run/work by itself, without a monitor constantly plugged in.

## WiFi
You can connect the Pi to Internet via a phone hotspot, USB-Ethernet adapter, or on [BU 802.1x](https://www.scivision.co/connecting-to-boston-universitys-802-1x-wifi-from-a-linux-device/)

## Python
For those who choose to use Python, here are a few tips:

---

Error: 

> libf77blas.so.3 cannot open shared object file

This means that Numpy was installed (probably via `pip`) without `libblas-dev` installed first.
The easiest way to handle this is to:
1. `pip uninstall numpy`
2. `apt install python3-numpy`

---

If you get various import error with `import cv2`, here are the usual libraries you need:
```sh
apt install libwebp-dev libtiff-dev libjasper-dev libilmbase-dev libopenexr-dev libgstreamer1.0-dev libavcodec-dev libavformat-dev libswscale-dev libqtgui4 libqt4-test
```