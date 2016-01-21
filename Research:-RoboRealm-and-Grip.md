*Research by: Osher*

# RoboRealm
### What is it and what can it do?
- RoboRealm processes images
- RoboRealm is an application for use in computer vision, image analysis, and robotic vision systems.
- You can use RoboRealm to track positional markers, follow lines, track balls, and augment camera images with additional visual graphics. RoboRealm is an ideal vision platform for the Hybrid Autonomous period and human controlled parts of the competition (i.e. Augmented Driving).
- Used to detect retroreflective tape
- [RoboRealm](http://www.roborealm.com/index.php)

### Detecting Retroreflective Tape
- Create black and white image (Adaptive Threshold module)
- Convert shapes to convex hulls
- Subtract hulls from shapes (allows for detection of the unique ‘U’ structure)
- Take away any small blobs (under 100 pixels) (Blob Filter)
- Only the high goal is left
- It is now easy to detect how off center the goal is and to overlay the original image with the highlighted high goal and an arrow showing how off center it is.
- [Find Target](http://www.roborealm.com/FRC2016/Find_Target_1.php)

### System Configurations
- Preferably be onboard because of the limited bandwidth (low res images make inaccurate image processing)
- LED Ring around the camera allows for detection of retroreflective tape on high goals
- Kinect is best for fastest and no background noise image processing
- [RoboRealm Config](http://www.roborealm.com/FRC2016/Computing.php)

### Using RoboRealm
- Use one of our 5 limited free copies which FRC teams receives (Registration Code on TIMS (not STIMS!)) [RoboRealm FRC 2016](http://www.roborealm.com/FRC2016/index.php)
- Follow this tutorial: [RoboRealm Tutorial](https://www.youtube.com/watch?v=HRTn2lo7dgA)
- Setup Camera using Camera button (bottom and picking which camera in Options (top)
- Run filters on footage by selecting them on the Pallete (left) - and managing them at the Pipeline (bottom)
- Some examples are RGB_Filter (filter by color), Center_Of_Gravity (detects the center of pixels), Blob_Size (filter by sizes of blobs)
- Deselect Run (top) to see original video

# Different Cameras
### Kinect
- Doesn’t require separate LED’s to illuminate tape (although IR LED’s can enhance it)
- Requires netbook/laptop/etc. (hard to use smaller embedded devices like the Raspberry PI)
- Needs 12V (and to be connected to the battery which requires cutting the cable)
- Uses IR (less noisy than visible light) - projects dots and receives them
- Determines depth
- Lens warping automatically dealt with
- Attaching foam to the projector to blur allows for more spread and less spotty vision
- Using IR without RGB and using a lot of Color Balance/Contrast allows for detection of only the retroreflective tape 
- [Kinect IR](http://www.roborealm.com/FRC2016/Kinect_IR.php) (image capture with RoboRealm and blurred IR at bottom)

### Axis
- Radial distortion (can be fixed)
- Green LED Ring is easily mountable
- Axis Camera (image capture with RoboRealm middle, radial distortion lens correction at bottom)

### Webcam
- Can be small and strategically placed
- Requires host (such as Raspberry PI)
- Optical zoom is higher quality than the fixed Axis/Kinect (zooms automatically to an extent based on object distance)
- Might have radial distortion
- [Webcam](http://www.roborealm.com/FRC2016/Webcam.php) (image capture with RoboRealm middle, zoom demonstration at bottom)

[Retroreflection Page](http://wpilib.screenstepslive.com/s/4485/m/24194/l/288983-target-info-and-retroreflection)  
[CD RoboRealm](http://www.chiefdelphi.com/forums/showthread.php?p=1515560#post1515560)  
[RoboRealm Config](http://www.roborealm.com/FRC2016/Computing.php)

# GRIP
### What is it and what can it do?
- GRIP (the Graphically Represented Image Processing engine) is a program for rapidly prototyping and deploying computer vision algorithms, primarily for robotics applications. It has been released with features designed for the 2016 FIRST Robotics Competition Season.
- Built on the JavaFX platform and uses OpenCV
- Allows FRC Teams to use vision processing without devoting much time to learning new languages and how to use complicated software
- Works on Windows, Mac OS, and Linux

### System Configurations
- Preferably run onboard via roboRIO
- [Deploy to the Robot](https://github.com/WPIRoboticsProjects/GRIP/wiki/Tutorial:-Deploy-to-the-Robot)

### Interface
- Connect blocks with adjustable settings to each other which will run output-to-input via connections
- [UI Overview](https://github.com/WPIRoboticsProjects/GRIP/wiki/UI-Overview)

### Detecting Retroreflective Tape
- CV Resize Image -> Use HSV Threshold to detect targets -> Find Contours -> Filter Contours -> Publish to Network Tables
- [Finding Target](http://wpilib.screenstepslive.com/s/4485/m/50711/l/481750-using-grip-for-the-2016-game)

### Using GRIP for realzies (detecting retroreflective tape)
- Install the dmg at the bottom [GRIP Download](https://github.com/WPIRoboticsProjects/GRIP/releases/tag/v1.0.0)
- You can get sample images of the field from FRC at [Vision Target Images for 2016](https://usfirst.collab.net/sf/frs/do/viewRelease/projects.wpilib/frs.2016_field_images.vision_target_images_for_2016)
- In the Operation Palette, click `CV Resize Image -> Use HSV Threshold to detect targets -> Find Contours -> Filter Contours -> Publish to Network Tables` to add them to the Pipeline at the bottom of the screen
- Drag and drop the outputs at the bottom of each block to the inputs at the top of the next [UI Overview](https://github.com/WPIRoboticsProjects/GRIP/wiki/UI-Overview)
- Change the values of each block to work [Finding Target](http://wpilib.screenstepslive.com/s/4485/m/50711/l/481750-using-grip-for-the-2016-game)

[Java Functions](https://github.com/WPIRoboticsProjects/GRIP/wiki/Tutorial:-Run-GRIP-from-a-CPP-or-Java-FRC-program)  
[GRIP /r/frc thread](https://www.reddit.com/r/FRC/comments/40hpbf/vision_tracking_with_the_new_control_system/)  
[GRIP](https://github.com/WPIRoboticsProjects/GRIP)  
[ScreenSteps GRIP page](http://wpilib.screenstepslive.com/s/4485/m/50711)

### The Field Environment
- Tower is grey with black lines (bricks)
- Alliance colored (switch when captured and reduced when scoring) vertical lines of tower - mounted with 2 Phillips Color Kinetics iColor Flex LMX LED light strings
- Alliance colored flag above tower (switches when captured
- Black rungs on tower
- Intervaled black squares on tower top
- Each player station is green (entering the field), yellow (autonomous), and red/blue (- alliance color during teleop) via Phillips Color Kinetics iColor Flex LMX LED light string
- Stack lights above each player station with amber light and alliance colored lights
- Metallic grey walls and such
- GREEN CARPET

## A Comparison

### RoboRealm
- Harder to use
- More operations --> more things we can do
- Probably faster?

### GRIP
- Easy to use
- Limited operations
- Less efficient?