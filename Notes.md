
## Connect to Pi

SSH is universally used to remotely access embedded computers.
[Enable SSH server](https://www.raspberrypi.org/documentation/remote-access/ssh/)
on the Pi by putting an empty file named `ssh` into SD card `/boot` partition.


You can connect to the Raspberry Pi running Raspbian in several ways, including:
* [SSH over micro-USB](https://learn.adafruit.com/turning-your-raspberry-pi-zero-into-a-usb-gadget/ethernet-gadget)
* micro-USB to Ethernet adapter (provided by you)

In general, some micro USB cables are "charge-only", they don't make a data connection. There isn't an easy way to tell this besides swapping with a known good microUSB data cable.

You also have the option of using an HDMI cable (provided by you) to connect the Pi to an HDMI monitor for initial setup.
However we expect by project completion that the team has made the Pi boot and run/work by itself, without a monitor constantly plugged in.

**Important** change the Raspberry Pi default password--BU is constantly scanned, every computer hundreds or thousands of times a day by hackers. Numerous previous teams have had Raspberry Pi's (and other SSH servers with default passwords) hacked shortly after setup since they didn't change the default password.

### WiFi
You can connect the Pi to Internet via a phone hotspot, USB-Ethernet adapter, or WiFi.
BU's 802.1x WiFi can be configured by editing `/etc/wpa_supplicant/wpa_supplicant.conf`.
However, using 802.1x with a Raspberry Pi is not recommended due to risks of others getting your BU login info, with which they could do anything. 
```
network={
ssid="BU (802.1x)"

key_mgmt=WPA-EAP
pairwise=CCMP TKIP
eap=TTLS PEAP MSCHAPV2
identity="Your BU login"
password="your Kerberos Password: be aware others can read this file!"
phase2="auth=MSCHAPV2"
}
```
Note that anyone who finds your SD card would be able to read your BU Kerberos password, so I avoid using BU 802.1x WiFi with devices like the Raspberry Pi.

## Editing video
`ffmpeg` is a universal tool for editing and viewing video

* lossless video time cut `ffmpeg -i raw.avi -ss 00:10 -c:v copy rawcut.avi`
* rotate video (lossy unless lossless codecs used) `ffmpeg -i raw.avi -vf "transpose=2" -c:v ffv1 rawrot.avi`


## Python
For those who choose to use Python, here are a few tips:


### sudo
In general with any operating system, one should not use Administrator or `sudo` unless they really need to.
The most typical case is `sudo apt install`.

### Version
Debian is perhaps the last major Linux distribution to default to Python 2.
Since most programs require Python 3, use commands on Debian like:
```sh
python3 myprog.py

python3 -m pip install mypkg
```
to ensure that Python 3 instead of Python 2 is used.
Do not use `sudo` with `pip` to avoid making a big mess.

### Numpy
Error: 

> libf77blas.so.3 cannot open shared object file

This means that Numpy was installed (probably via `pip`) without BLAS development libraries installed first.
The easiest way to handle this is to:
1. `pip uninstall numpy`
2. `apt install python3-numpy`

### OpenCV
For any language, you don't want to compile OpenCV on a Pi Zero as that would take hours.
For OpenCV in Python in general I simply use [opencv-python](https://pypi.org/project/opencv-python/)

If you get various import errors or library missing errors with `import cv2`, here are the usual libraries you need:
```sh
apt install libwebp-dev libtiff-dev libjasper-dev libilmbase-dev libopenexr-dev libgstreamer1.0-dev libavcodec-dev libavformat-dev libswscale-dev libqtgui4 libqt4-test
```

## Headless X11
If you find yourself with an application that needs to have X11 running, even though you're not actually using a display with a device, virtual framebuffers can be a workaround:

1. install XVFB
   ```sh
   apt install xvfb
   ```
2. create a file ~/xvfb.sh:
   ```sh
   #!/bin/bash
   Xvfb :99 -screen 0 1024x768x16 &
   export DISPLAY=:99
   ```