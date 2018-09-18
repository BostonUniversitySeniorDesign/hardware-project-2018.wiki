Computer Vision and Machine Learning algorithms are burdensome on a CPU like the Pi Zero--they run very slowly.
Consider low-dimensional techniques exploiting the observational geometry--this is a first step to almost any remote sensing problem.
You may find you don't need OpenCV or ML libraries for this problem.
The combination of facts below can be 
[exploited](https://github.com/BostonUniversitySeniorDesign/hardware-project-2018/wiki/Example-Data) 
with the h.264 motion compression data output for example by the 
[PiCamera library](https://picamera.readthedocs.io/en/release-1.13/api_array.html?highlight=motion#pimotionarray).

![FFT-based lane automobile detection](https://raw.githubusercontent.com/BostonUniversitySeniorDesign/hardware-project-2018/master/out.gif)


## Automobile characteristics
A couple things distinctive about traveling automobiles are that they are
* large -- the biggest things moving except perhaps for trains in most cases
* fast -- a lot faster than bicycles and pedestrians except in highly congested areas

## Spatial constraints
Let's assume the automobiles are restricted to a single lane within our field of view.
Assuming we're near at a highway interchange or intersection, automobiles tend to stay in their lane.
This fact can be exploited to reduce a 2-D spatial problem to a 1-D spatial problem per lane.

## Temporal constraints
Assume most of the time the automobiles are moving at a constant rate in the field of view (at least for a given block of time).
Perhaps we could eliminate the need to track individual cars if we make our sampling time (frames/second) slow enough so that most of the time, a particular automobile has passed out of the field of view before the next sample (image) is taken?

