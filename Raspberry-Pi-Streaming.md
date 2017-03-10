
### Table of Contents
i. [Raspberry Pi Side (Pi 3)](#pi3)  
ii. [Windows Side](#windows)  

<a name="pi3"></a>
## I. Raspberry Pi Side (for Pi 3)

**Last Updated:** 02/17/2017

We are currently using `raspivid`'s built-in TCP server in a while loop.

```
while sleep 1; do raspivid -n -o tcp://0.0.0.0:2224 -l -fps 30 -w 640 -h 480 -t 0 -b 1000000; done
```

This is wrapped in a while loop, which means that it will try to reconnect if either side dies.

<a name="windows"></a>
## II. Windows Side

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
