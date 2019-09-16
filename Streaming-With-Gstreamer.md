Adapted from [https://rianadon.github.io/blog/2019/04/04/guide-to-h264-streaming-frc.html#org5821553](https://rianadon.github.io/blog/2019/04/04/guide-to-h264-streaming-frc.html#org5821553)

Prerequisites: `wget`, `brew`, `make`  
Time to complete: 5 minutes

1. Install `gstreamer-1.0` if not already installed:  
[Linux](https://gstreamer.freedesktop.org/documentation/installing/on-linux.html?gi-language=c)  
[Windows](https://gstreamer.freedesktop.org/documentation/installing/on-windows.html?gi-language=c)   
MacOS:   
`$ brew install gstreamer gst-plugins-good gst-plugins-bad gst-plugins-ugly`
  
  

2. Check `gstreamer` version:  
`$ gst-launch-1.0 --version`

3. Install the rtsp server:  
`$ wget http://gstreamer.freedesktop.org/src/gst-rtsp-server/gst-rtsp-server-VERSION.VERSION.VERSION.tar.xz`  
`$ tar -xf gst-rtsp-server-VERSION.VERSION.VERSION.xz`   
`$ rm gst-rtsp-server-VERSION.VERSION.VERSION.tar.xz`   
`$ cd cd gst-rtsp-server-VERSION.VERSION.VERSION`   
`$ export PKG_CONFIG_PATH=/usr/local/opt/openssl/lib/pkgconfig:/usr/local/opt/libffi/lib/pkgconfig`  
`$ ./configure`   
`$ make -j4`   

4. Test stream:  
`$ cd examples`   
Server:      
`$ ./test-launch -p 5800 "( avfvideosrc  ! x264enc tune=zerolatency bitrate=1500 threads=4 ! rtph264pay config-interval=1 name=pay0 pt=96 )"`   
Client (must have `gstreamer` installed but does not need the rtsp server):   
`$ gst-launch-1.0 rtspsrc location=rtsp://SERVER_IP:5800/test latency=0 \
                               ! rtph264depay ! decodebin ! autovideosink`

