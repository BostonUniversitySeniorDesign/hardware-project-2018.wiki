
## Editing video
`ffmpeg` is a universal tool for editing and viewing video

* lossless video time cut `ffmpeg -i raw.avi -ss 00:10 -c:v copy rawcut.avi`
* rotate video (lossy unless lossless codecs used) `ffmpeg -i raw.avi -vf "transpose=2" -c:v ffv1 rawrot.avi`

## sudo
In general with any operating system, one should not use Administrator or `sudo` unless they really need to.
The most typical case is `sudo apt install`.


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

However, note there is a CPU cost incurred by having plots generated.
Normally we try to avoid generating plots on the embedded system itself in remote sensing applications because of the large CPU usage needed for making plots in general.