For those who choose to use Python, here are a few tips:

[OpenCV](https://github.com/BostonUniversitySeniorDesign/hardware-project-2018/wiki/OpenCV) has been moved to its own page. 
OpenCV is not necessary for this project, but feel free to use it.

## Virtual environments
There is no need to use Python virtual environments.
This has been causing confusion for those unfamiliar who then don't see the libraries they installed into the global environment.

## Version
Debian is perhaps the last major Linux distribution to default to Python 2.
Since most programs require Python 3, use commands on Debian like:
```sh
python3 myprog.py

python3 -m pip install mypkg
```
to ensure that Python 3 instead of Python 2 is used.
Do not use `sudo` with `pip` to avoid making a big mess.

## Numpy
Error: 

> libf77blas.so.3 cannot open shared object file

This means that Numpy was installed (probably via `pip`) without BLAS development libraries installed first.
The easiest way to handle this is to:
1. `pip uninstall numpy`
2. `apt install python3-numpy`
