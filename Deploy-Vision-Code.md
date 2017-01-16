
**Time Required:** 5-10 minutes

**Prerequesites:** Robot, Raspberry Pi with OpenCV, laptop/driver station

## TL;DR
If you have an already set up bot. Just do this:

1. Open `pipeline.grip` from `2017-Vision`
2. Adjust thresholds
3. At the top, `Tools` -> `Generate Code` (python)
4. `scp pi@IP_ADDRESS PATH_TO_FILE`
5. `ssh pi@IP_ADDRESS` (password: raspberry) and run `GripRunner.py`

## I. Connect
1. Check connections and power
   * Robot is turned on
   * Raspberry Pi is powered and on
   * Pi and roboRIO are connected to router
2. Connect to robot wifi (probably '4904')
3. Connect to pi
   * Find ip by running `arp -a` in terminal. There should be a device specially named (like pi.lan)
   * Access the pi by running `shh pi@IP_ADDRESS` where `IP_ADDRESS` is either the number listed in `arp -a` (e.g. `10.49.4.80`) or the device name (e.g. 	`pi.lan`)
   * Alternatively check our [pi tutorial](https://github.com/RoboticsTeam4904/wiki/wiki/Setting-Up-the-Raspberry-Pi)

## II. GRIP

1. Get GRIP from its [Releases](https://github.com/WPIRoboticsProjects/GRIP/releases)
2. Clone our Vision Repository [2017-Vision](https://github.com/RoboticsTeam4904/2017-Vision)
3. In GRIP, open `pipeline.grip` from `2017-Vision`
4. If there is no stream, add an IP Camera
   * `Add Source` in the bottom left. Add IP Camera `http://IP_ADDRESS:8080/stream/video.mjpeg`, where `IP_ADDRESS` is the one from before.
   * Disconnect the old source from the pipline (click on dot) and connect new camera source (drag and drop from camera to pipeline `Input`
5. Adjust thresholds with filters
   * Start with all thresholds fully stretched.
   * One by one, raise and lower each end until the target disappears.
   * Adjust the threshold to be close to the point of disappearing but with some extra space.

## III. Publish to Pi
1. At the top of the grip Window, open `Tools` -> `Generate Code`
2. Select `python` as the language, and change `Save Location` to somewhere usable
3. SCP the generated `grip.py` to the pi by running `scp pi@IP_ADDRESS PATH_TO_FILE` with the previous `IP_ADDRESS` and `PATH_TO_FILE` as what you chose in `Save Location`