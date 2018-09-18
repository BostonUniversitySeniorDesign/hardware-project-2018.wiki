Matlab supports the Pi and other embedded platforms via indirect means.
There is an alternative, perhaps easier and free way to run Matlab code on the Pi and in general: GNU Octave.
Octave runs many base Matlab functions directly.
On many Linux platforms including the Pi, Octave is simply installed by;
```sh
apt install octave
```
Octave is a viable means for prototype and even deployed embedded systems, particularly for those experienced with Matlab.

## faster install
In general, one can install basic features of a program by not installing additional recommended packages.
This saves disk space and reduces install-time download data.
One can choose to install the omitted prereqs later.
```sh
apt install --no-install-recommends octave
```