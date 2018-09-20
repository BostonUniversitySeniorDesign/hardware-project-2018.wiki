SSH is universally used to remotely access embedded computers.
[Enable SSH server](https://www.raspberrypi.org/documentation/remote-access/ssh/)
on the Pi by putting an empty file named `ssh` into SD card `/boot` partition.


You can connect to the Raspberry Pi running Raspbian in several ways, including:
* [SSH over micro-USB](https://learn.adafruit.com/turning-your-raspberry-pi-zero-into-a-usb-gadget/ethernet-gadget) (most use this)
* micro-USB to Ethernet adapter (optional, provided by you)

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

The BU Guest WiFi can be used by emailing `ithelp@bu.edu` with:
1. WiFi MAC address of Pi
2. that it's for ECE Senior Design