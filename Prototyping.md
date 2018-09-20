One way to deal with the data as a two-person team for prototyping is:

1. capture video with the Pi camera
2. transfer data to laptop and share
3. iterate code on Pi as it may run 1000x or more slower vs. laptop

The final video processing code needs to run on the Pi itself, not processed externally of course.
Since the Pi Zero has a slow CPU, this means you may get only 1 fps on the Pi vs. 200 fps on your PC with the same algorithm.
Cropping the video and reducing resolution are two ways to increase processing speed--as long as you don't wipe out the data you need to process!

## running unattended code
`cron` can be used to run code at bootup, or `/etc/rc.local`. 

Example `crontab -e`:
Note: you need to include any PATH that you might need. At the top I put
```sh
PATH=/usr/bin:/bin:/home/pi/.local/bin
```
and then at the bottom
```
@reboot python3 /home/pi/code/myprogram.py ~/data
```

To start a program and then disconnect while the code continues running, consider `screen`.