For simplicity "Pi" refers to the Raspberry Pi Zero W loaned to you by EC463 staff for this miniproject.

The essential task is to estimate relative numbers of automobiles traveling a segment of road vs. time.
For example, relatively how many automobiles pass a road segment per 10 minute interval, or other interval of your choice. 
The interval should be about 10 minutes or less to be useful considering dynamic traffic patterns in cities.
A system that tracks cars at 30 fps is probably impractical with a Pi Zero, but getting an automobile count once per second or once per 10 seconds is doable with a Pi Zero.
In fact, since we don't have enough CPU to track cars, what we can do instead is to deliberately just update once every second or few seconds and assume by then the cars we already counted have passed out of our region of interest.

This problem is representative of many Senior Design projects and real world projects in that you don't have enough CPU power, don't have a wide array of sensors, or enough battery power, etc. to track things exactly.
Instead you have a weak CPU and mediocre sensor, and have to make relative estimates.

The fundamental reason for (and expectations for) this assignment is to bring everyone's skill level up for tasks like:
1. load an embedded computer with a program that [runs by itself](https://github.com/BostonUniversitySeniorDesign/hardware-project-2018/wiki/Prototyping#running-unattended-code) (without keyboard, monitor)
2. collect sensor (video) data and **process that data _on the embedded system_ to a small output file** (automobiles per unit time filesize is kilobytes or megabytes instead of raw video gigabytes or terabytes)
3. basic analysis of algorithm and interpreting algorithm output (what does this plot mean, why didn't it perform as well as desired).  The plots would typically be generated on your laptop from the data file output from the Pi.

## Operating system
This category is 10% of the miniproject grade.
There are very large numbers of tutorials on the web for this portion.

You are responsible to:
1. obtain a micro SD card -- we suggest a 16 GB or larger, with Class 10 / UHS-1 performance or better. This costs about $10 and you can keep it for yourself after the project.
2. Install an operating system for the Pi on the micro SD card.
3. install an SSH client on your computer to communicate with the Pi's SSH server that you enabled.
4. retrieve the Pi's unique serial number in `/proc/cpuinfo` and put as file `.serial_number` in the top of your miniproject GitHub repo.


## Programming
35% of the miniproject grade is for the effectiveness, code quality, and output quality of the working code uploaded to GitHub and made accessible to EC463 staff. 
EC463 staff may run your code on a Pi Zero W as part of the evaluation to reproduce your results.

We expect you will output a file that contains estimated number of cars traveling the road segment per time interval (10 minute interval or less).
It isn't necessary to make a database for this.
For example, it could be simply a CSV or HDF5 file with timestamps and estimated number of cars per time interval.
The idea is that you couldn't store all the video on the SD card, you would store only this output file which is far smaller in filesize than the video.

Evaluation factors include:
* reinventing the wheel: making your own algorithms akin to library functions is not always an effective use of time (e.g. on the job, grad school).
* code length: generally we do *not* expect hundreds of lines of code. This project can be done in much less than 100 lines of code.
* readability/style: appropriate comments in the code such that colleagues can understand, and that demonstrate team understanding to EC463 staff

In general, when considering which programming language to use, the engineer should be thinking about:
* development time (particularly in prototypes like this)
* hardware libraries (in this case, which languages have easy access to the Pi NoIR camera?)
* software libraries (which languages easily deal with 3-D and 4-D image data arrays)
* availability (which languages are easy to install and run efficiently on a Pi?)

Remember: We know that most EC463 students don't have background in machine learning / computer vision--which are not needed for this project. Just first semester signal processing (Fourier transform).
We and your future supervisors and colleagues expect that you can make a reasonable first pass at this task using readily available information and examples.

**You can assume the camera will be in one location, the algorithm doesn't have to work at multiple camera locations e.g. highway vs. street. Pick one location you like that has a reasonable amount of traffic i.e. not a dead end street or alleyway**

## Report
35% of the miniproject grade is for the report.
Roughly the equivalent of a 2 page report (not counting images, video) is expected.
We aren't concerned with exact report length, just get your message across well.

Please make the report as a Wiki within your miniproject GitHub repo.
Your GitHub code & report is to be turned in **Thursday Sept 20, 2018**.


In the report, explain your results with content including:
* Estimate the system performance with regard to false detection and false negatives, i.e. compare with what you counted by manually looking at a short segment of video.
* How do you think the system could be improved? (E.g. accuracy, energy)
* explain a bit about your chosen algorithm. Chances are you're using library functions--why did you choose them? (Performance, accuracy, ...)
* from the output file you created (for example, CSV, HDF5, etc.) plot the estimated number of cars traveling the road segment per time interval (10 minute or less time interval)

Remember: We are assuming this is perhaps the first time you've tried to process streaming video. However, there is a lot of information and examples on the Web for video processing tasks like this, so we expect you to perform well relative to your peers.

## Individual contribution
20% of the grade is based on evidence of individual contribution to the project as seen from software and design contribution.
Your team should indicate in your Wiki who did what. For example:

* Jane: coding for video acquisition, autosaving processed data to disk
* Jack: installed OS, optimized counting algorithm parameters


## Scoring notes
Again we know the counting may be rudimentary.
What we are most looking for is that:
1. Pi boots and runs program by itself
2. This program outputs a small data file of car count vs. time, having processed the video onboard the Pi to produce this output file
3. You generate plot(s) on your laptop having copied over this small output data file, and can explain what you did in a reasonable way.

Just having unprocessed video and hand-counted cars would be only a portion of what is required, missing the main point of processing the video to extract information.
We are grading this having in mind that your team may never before have processed video or used computer vision/machine learning, but that you have had a signal processing and programming class.