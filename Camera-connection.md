To access the camera via `/dev/video0` the `v4l2` kernel module must be loaded. 
The camera will literally appear as a file `/dev/video0`

I usually do this by adding to `/etc/modules`
```
bcm2835-v4l2
```
and then it will be always available (after you reboot once)