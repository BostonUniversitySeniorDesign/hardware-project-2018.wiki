To access the camera via `/dev/video0` the `v4l2` kernel module must be loaded. The camera will literally appear as a file `/dev/video0`

This is how OpenCV accesses the camera, for example.