
OpenCV is not necessary for this project, but for those who so choose, here are some notes (particularly for OpenCV in Python):

For any language, you don't want to compile OpenCV on a Pi Zero as that would take hours.
For OpenCV in Python in general I simply use [opencv-python](https://pypi.org/project/opencv-python/).
Note: there is semmingly a bug in the PyPi 3.4.3 release for ARMv6 that gives an error like:

> THESE PACKAGE DO NOT MATCH THE HASHES FROM THE REQUIREMENTS FILE

To work around this, simply use OpenCV 3.4.2.17:
```sh
python3 -m pip install opencv-python==3.4.2.17
```

If you get various import errors or library missing errors with `import cv2`, here are the usual libraries you need:
```sh
apt install libatlas-base-dev libwebp-dev libtiff-dev libjasper-dev libilmbase-dev libopenexr-dev libgstreamer1.0-dev libavcodec-dev libavformat-dev libswscale-dev libqtgui4 libqt4-test
```
