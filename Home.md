
[![car detection](https://img.youtube.com/vi/GdZNIYrxxik/0.jpg)](https://www.youtube.com/watch?v=GdZNIYrxxik)

It is perhaps easier and certainly far less computationally expensive to solve this problem without OpenCV.
Notice the 
[motion signal](https://github.com/BostonUniversitySeniorDesign/hardware-project-2018/blob/master/motdet.py) 
from the PiCamera library.
A big bright high SNR signal.
Cars normally travel in lanes -- a 
[parallel 1-D](https://github.com/BostonUniversitySeniorDesign/hardware-project-2018/wiki/Non-CV-ML-approaches)
 problem!

## Motivation
Many cites and localities are interested in improving public health by encouraging larger proportions of bicycles, scooters, walking and mass transportation vs. automobiles.
According to [WHO 2016](http://maps.who.int/airpollution/), 92% of the world's population lives in areas with air pollution exceeding WHO limits.
One way to understand sources/trends driving local air pollution is by monitoring vehicle traffic vs. time.

Having an inexpensive sensor that could be stuck almost anywhere is useful.
It's also useful to have a low cost sensor.
An IMX219 camera module is offered for about $8 on Alibaba, and the Raspberry Pi Zero W is widely available for $5.
A small 1200 mW solar panel and 5000 mAh battery is available for about $10, so for about $25 in quantity, one might have a widely deployable traffic activity monitor based on the Raspberry Pi Zero W.

This project aims to count automobiles (trucks, cars) over time on city streets near the University.
We do not assume special license plates, stickers or any other special vehicle type indication except its natural characteristics from the factory.
This project assumes the student will know how to use essential Linux terminal-based programs including `ssh`.

## Engineering objectives
This miniproject is like that seen in certain job interviews, and tests several fundamental practical applications of ECE concepts expected at early career ECE jobs including:

* applying loops to process streaming data
* counting irregularly sized data
* using imperfect sensors with messy data
* reusing code effectively
* constructing a framework to tackle a problem efficiently
* seeking out information independently without getting lost in the details
* using the terminal/shell command line
* working with an embedded operating system

## Assumptions
Due to the limited time for this project, we make simplifying assumptions:
* You can optionally choose to have your system work only during part of a 24-hour day. For example, daylight hours or nighttime, as the algorithm needed may be different for night vs. day.
* System need only work in one location, street, highway, etc.  Not a dead end street or alley or other location with little traffic.
* no snow, rain, dust storm, high winds--a fair to good weather day
* live data is not needed. While the devices have WiFi and Bluetooth, expect WiFi to be weak / unreliable.

This is a short/fast project, so focus on the key issues and think about programming languages that are fast to develop in vs. the most CPU efficient (e.g. scripted vs. most compiled languages).
Depending on what language/libraries you use, this can be done in as little as 25 lines of code (plus another 10 or so lines to write the automobile count vs time to disk and other housekeeping tasks).
