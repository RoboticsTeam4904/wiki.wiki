**Prerequesites:** [Eclipse installation](Installing-Eclipse-and-Command-Line-Tools-(via-Homebrew))  
**Time Required:** 5-10 minutes, depending on internet speed

*Note: When there is a WPILib update available, you should update the plugin ASAP. If you do not do this, do not expect any code on your computer to work (it still might, but do not expect it to).*

1. Open `Eclipse`.
3. Select to `Help → Install New Software` from the system menu bar (at the top of the screen).
4. Select `edu.wpi` from the "Work with:" menu if it appears. If that option does not appear, click the `Add...` button, choose an arbitrary name (like "WPILIB"), then enter in the location field the following URL: ```http://first.wpi.edu/FRC/roborio/release/eclipse/```. Click `OK`.
![Work with: wpilib](http://roboticsteam4904.github.io/wiki/images/updating_wpilib/work_with.png)
5. Check the box to the left of `WPILib Robot Development`.
6. Click `Next`.
7. Click `Next` again.
8. Click the radio button to the left of `I accept the terms of the license agreement`.
![I accept](http://roboticsteam4904.github.io/wiki/images/updating_wpilib/i_accept.png)
9. Click `Finish`.
10. Wait for the `Installing Software` dialog to complete, or click `Run in Background`. The download may take a while (~28MB last I checked).
11. You will be warned of installing unsigned software. In general, you should only install software when you trust the party you downloaded it from. However, in this case, you must ignore that best practice and click `OK` anyway. 😁
![Unsigned software](http://roboticsteam4904.github.io/wiki/images/updating_wpilib/unsigned_software.png)
12. When prompted, click `Yes` to restart Eclipse. When Eclipse opens again, the WPILib plugin should have been updated.
13. Verify that the installation was successful by checking for the WPILib menu in the menu bar—if you see it, then the installation succeeded and you should proceed to step 13. Otherwise, try the installation procedure from step 2 again (and escalate to a senior programming member if this occurs more than once).
![WPILib in the Menu Bar](images/wpilib-in-menu-bar.png)
14. Finally, configure your installation: Select from the system menu bar: `Eclipse → Preferences` [ or press **&#8984;&comma;** ].
![WPILib Preferences in Eclipse](images/wpilib-preferences.png)
15. In the left-hand list, you should see an item called "WPILib Preferences". Click on it.
16. In the "Team Number" field, type "4904" (without the quotes). Leave all other preferences the same.
17. Click "Apply" in the bottom right corner, and then "OK" beneath it.

***You're all done!***

### Troubleshooting
**`edu.wpi` does not appear in the `Work with:` list**
Have you installed the WPILib plugin? If you haven't, you'll have to type in the URL manually: `http://first.wpi.edu/FRC/roborio/release/eclipse/`.