Adapted from [https://rianadon.github.io/blog/2019/04/04/guide-to-h264-streaming-frc.html#org5821553](https://rianadon.github.io/blog/2019/04/04/guide-to-h264-streaming-frc.html#org5821553)

* **Time Required:** ~5 minutes

* **Prerequisites** 
     * [`brew`](https://brew.sh/)
     * `wget` : `$ brew install wget`
     * `make` : `$ brew install make`

## Streaming With Gstreamer
- [Streaming With Gstreamer](https://github.com/RoboticsTeam4904/wiki/wiki/Streaming-With-Gstreamer/#streaming-with-gstreamer)
     - [Install `gstreamer-1.0`](https://github.com/RoboticsTeam4904/wiki/wiki/Streaming-With-Gstreamer/#install-gstreamer-10-if-not-already-installed)
     - [Check `gstreamer` version](https://github.com/RoboticsTeam4904/wiki/wiki/Streaming-With-Gstreamer/#check-gstreamer-version)
     - [Install the rtsp server](https://github.com/RoboticsTeam4904/wiki/wiki/Streaming-With-Gstreamer/#install-the-rtsp-server)
     - [Test stream](https://github.com/RoboticsTeam4904/wiki/wiki/Streaming-With-Gstreamer/#test-stream)
          - [Server](https://github.com/RoboticsTeam4904/wiki/wiki/Streaming-With-Gstreamer/#server)
          - [Client](https://github.com/RoboticsTeam4904/wiki/wiki/Streaming-With-Gstreamer/#client-must-have-gstreamer-installed-but-does-not-need-the-rtsp-server)

##  Install `gstreamer-1.0` if not already installed:  
[Linux](https://gstreamer.freedesktop.org/documentation/installing/on-linux.html?gi-language=c)  
[Windows](https://gstreamer.freedesktop.org/documentation/installing/on-windows.html?gi-language=c)   
MacOS:   
`$ brew install gstreamer gst-plugins-good gst-plugins-bad gst-plugins-ugly`
  
  

##  Check `gstreamer` version:  
`$ gst-launch-1.0 --version`

##  Install the rtsp server:  
`$ wget http://gstreamer.freedesktop.org/src/gst-rtsp-server/gst-rtsp-server-VERSION.VERSION.VERSION.tar.xz`  
`$ tar -xf gst-rtsp-server-VERSION.VERSION.VERSION.xz`   
`$ rm gst-rtsp-server-VERSION.VERSION.VERSION.tar.xz`   
`$ cd cd gst-rtsp-server-VERSION.VERSION.VERSION`   
ONLY IF ON MacOS: `$ export PKG_CONFIG_PATH=/usr/local/opt/openssl/lib/pkgconfig:/usr/local/opt/libffi/lib/pkgconfig`  
`$ ./configure`   
`$ make -j4`   

##  Test stream:  
### Server:  
`$ cd examples`       
`$ ./test-launch -p 5800 "( avfvideosrc  ! x264enc tune=zerolatency bitrate=1500 threads=4 ! rtph264pay config-interval=1 name=pay0 pt=96 )"`   


### Client (must have `gstreamer` installed but does not need the rtsp server):   
`$ gst-launch-1.0 rtspsrc location=rtsp://SERVER_IP:5800/test latency=0 \
                               ! rtph264depay ! decodebin ! autovideosink`

