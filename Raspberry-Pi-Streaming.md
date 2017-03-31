
### Table of Contents
i. [Why H.264?](#why)  
ii. [Raspberry Pi Side (Pi 3)](#pi3)  
iii. [Windows Side](#windows)  

<a name="why"></a>
## I. Why H.264?

**Last Updated:** 03/17/2017

Conventional camera streaming systems use motion JPEG to send video to the driver station. This system is highly inefficient because that it sends a completely new JPEG image every frame to create a video. This means that it wastes a large amount of bandwidth sending the exact same image as what was previously on the screen. An H.264 encoder will send "keyframes" that achieve this same purpose, but will send small differential data between them. This allows for significantly lower data usage and higher visual quality. Keyframes are typically sent once every second or longer, allowing for a much higher quality image to be used, while still using less bandwidth than the equivalent MJPG encoder setup. The one downside with this system is the slightly increased latency. We have used many techniques to try to reduce latency that have ranged from using weird containers for the H.264 stream and other ways of capturing the data from the sensor, and have decided that the built-in `raspivid` command produces the best results when outputting a containerless h.264 stream which is then sent to the driver station over netcat. We then request the driver station to play back the stream at a higher framerate than the pi sends the video at to make sure that it always waits for the most recent frame. We have been able to achieve latencies of as low as 50 ms in our testing. We also can send full 1080P30 video at a reasonable quality with a slightly higher latency, but at an amazingly low 3 megabits making this possible during a match. We are working on a version of raspivid that is better tuned for low latency video streaming applications. 

<a name="pi3"></a>
## II. Raspberry Pi Side (for Pi 3)

**Last Updated:** 02/17/2017

We are currently using `raspivid`'s built-in TCP server in a while loop.

```
while sleep 1; do raspivid -n -l -fps 30 -w 640 -h 480 -t 0 -b 1000000 -ex sport | nc -l 2224; done
while sleep 1; do raspivid -n -l -fps 30 -w 640 -h 480 -t 0 -b 1000000 -ex sport -o tcp://0.0.0.0:2224; done
```

This is wrapped in a while loop, which means that it will try to reconnect if either side dies.

<a name="windows"></a>
## III. Windows Side

**Last Updated:** 02/17/2017

We are currently using `ncat` and `mplayer` for viewing the stream.

Download [`ncat`](https://nmap.org/download.html)

Download [`mplayer`](https://sourceforge.net/projects/mplayer-win32/)

We then use the command 

```
:while1

"C:\Program Files (x86)\Nmap\ncat.exe" 10.49.4.103 2224 | "C:\Program Files\MPlayer\mplayer.exe" -fps 60 -demuxer h264es -

goto :while1
```

`-fps` should be twice the Pi's `fps`.

This is wrapped in the equivalent of a while loop, which means that it will try to reconnect if either side dies.
