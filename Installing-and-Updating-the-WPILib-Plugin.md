**Time Required:** 5-10 minutes, depending on internet speed

*Note: When there is a WPILib update available, you should update the plugin ASAP. If you do not do this, do not expect any code on your computer to work (it still might, but do not expect it to).*

1. Open `Eclipse`.
2. Go to `Help --> Install New Software`.
3. If `edu.wpi` appears in the "Work with:" menu, select it. Otherwise, enter `http://first.wpi.edu/FRC/roborio/release/eclipse/`, click `Add...`, and name it "FRC" or something.
![Work with: wpilib](http://www.t4904.xyz/wiki/images/updating_wpilib/work_with.png)
4. Check the box to the left of `WPILib Robot Development`.
5. Click `Next`.
6. Click `Next` again.
7. Click the radio button to the left of `I accept the terms of the license agreement`.
![I accept](http://www.t4904.xyz/wiki/images/updating_wpilib/i_accept.png)
8. Click `Finish`.
9. Wait for the `Installing Software` dialog to complete, or click `Run in Background`. The download may take a while (~28MB last I checked).
10. You will be warned of installing unsigned software. In general, you should only install software when you trust the party you downloaded it from. However, in this case, you must ignore that best practice and click `OK` anyway. 😁
![Unsigned software](http://www.t4904.xyz/wiki/images/updating_wpilib/unsigned_software.png)
11. When prompted, click `Yes` to restart Eclipse. When Eclipse opens again, the WPILib plugin will have been updated.

### Troubleshooting
**`edu.wpi` does not appear in the `Work with:` list**
Have you installed the WPILib plugin? If you haven't, you'll have to type in the URL manually: `http://first.wpi.edu/FRC/roborio/release/eclipse/`.