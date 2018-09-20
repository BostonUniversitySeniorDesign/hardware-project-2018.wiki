
OpenCV is [not necessary](https://github.com/BostonUniversitySeniorDesign/hardware-project-2018/wiki/Non-CV-ML-approaches) for this project, but for those who so choose, here are some notes (particularly for OpenCV in Python):

For any language, you don't want to compile OpenCV on a Pi Zero as that would take hours.
For OpenCV in Python in general I simply use [opencv-python](https://pypi.org/project/opencv-python/).

## Install
Note: there is seemingly a bug in the PyPi 3.4.3 release for ARMv6 that gives an error like:

> THESE PACKAGE DO NOT MATCH THE HASHES FROM THE REQUIREMENTS FILE

To work around this, simply use OpenCV 3.4.2.17:
```sh
python3 -m pip install opencv-python==3.4.2.17
```

If you get various import errors or library missing errors with `import cv2`, here are the usual libraries you need:
```sh
apt install libatlas-base-dev libwebp-dev libtiff-dev libjasper-dev libilmbase-dev libopenexr-dev libgstreamer1.0-dev libavcodec-dev libavformat-dev libswscale-dev libqtgui4 libqt4-test
```

## Writing video
OpenCV's VideoWriter function will happily and silently fail, writing empty files (or none at all) if it is not initialized correctly.

```python
import cv2

fourcc = cv2.VideoWriter_fourcc(*'MJPG')

hv = cv2.VideoWriter('my.avi', fourcc, fps=10, frameSize=(640, 480))

for img in imgs:
    hv.write(img)


hv.release()
```
The "frameSize" is best set programatically (.shape of your image) because VideoWriter will silently fail and write empty files if it's not exactly right.

[Notes on CV2 codecs](https://github.com/scivision/pyimagevideo/blob/master/writeAVI_opencv.py)