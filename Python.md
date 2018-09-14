For those who choose to use Python, here are a few tips:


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
