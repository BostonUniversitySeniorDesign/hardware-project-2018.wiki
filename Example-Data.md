The Raspberry Pi can do video compression with the GPU, this is how such a minuscule ARMv6 CPU can play 1080p video and capture at 30+ frames/second.
The "difference" data can be 
[accessed](https://picamera.readthedocs.io/en/latest/recipes2.html#recording-motion-vector-data) 
as in the video below, where the left panel shows the magnitude of the difference, and the right frame shows the unprocessed video. This was done using a Pi Zero with Pi NoIR camera at approximately 30 fps (i.e. extremely fast as compared to what can be done on the Pi Zero CPU alone).

(Click preview to view video)

[![hand waving](https://img.youtube.com/vi/IjHmZZMT9O4/0.jpg)](https://www.youtube.com/watch?v=IjHmZZMT9O4)

This is the beginnings of just one of many ways the problem can be tackled.
The first time I did the project to show feasibility, I did it using another method altogether.

[![cars on highway](https://img.youtube.com/vi/8CbgAg_twcc/0.jpg)](https://www.youtube.com/watch?v=8CbgAg_twcc)

This counting video is from the data in the video above:
[![car detection](https://img.youtube.com/vi/GdZNIYrxxik/0.jpg)](https://www.youtube.com/watch?v=GdZNIYrxxik)
