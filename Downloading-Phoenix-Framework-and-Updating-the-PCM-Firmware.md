# **Downloading Phoenix Framework and Updating the PCM Firmware**

To be able to update the PCM Firmware, you must have the Phoenix Framework installed in the roboRIO.  
### Downloading Phoenix Framework:  
Alternate instructions:  
https://github.com/CrossTheRoadElec/Phoenix-Documentation#before-you-write-any-software  
Go to the section "**Before you write any software!**"

To download Phoenix framework, download the most recent installer here:  
http://www.ctr-electronics.com/control-system/hro.html#product_tabs_technical_resources  
Under "**Tech Resources**" with the name "**CTRE Phoenix Framework Installer [version number]**"  

Running the installer should make this window appear:  
![](https://RoboticsTeam4904.github.io/wiki/images/ctre-phoenix-install/framework-setup-welcome.png)
and after hitting "**Next**", should be replaced with a window similar to this:  
![](https://RoboticsTeam4904.github.io/wiki/images/ctre-phoenix-install/framework-setup-components.png)
where you should select C++/Java.  After that, the Phoenix LifeBoat application should be installed.  When opened, select the "**roboRIO Upgrade**" tab at the top.  Follow the given instructions in the tab.  
![](https://RoboticsTeam4904.github.io/wiki/images/ctre-phoenix-install/framework-setup-hero-lifeboat-imager.png)
"**Update RIO Web-based Config**" will install a new version of the Phoenix Framework into the roboRIO, and "**Revert RIO Web-based Config**" will re-install the previous version, as it will store the last version in memory.  Once updated, it is recommended to restart the programming applications being used to make sure the Phoenix Framework is installed.  Follow the instructions on this window, which will appear after the roboRIO is updated:  
![](https://RoboticsTeam4904.github.io/wiki/images/ctre-phoenix-install/framework-setup-roborio-updated.png)
### Updating the PCM
Alternate instructions:  
https://github.com/CrossTheRoadElec/Phoenix-Documentation#before-you-write-any-software
From the top.  

To update the PCM, go to the address "**roboRIO-4904-FRC.local**".  From here you should be able to see the devices on the robot.  Log in with the username "admin" and a blank password.  This will allow you to update the PCM.
Next, download the PCM Firmware here:  
http://www.ctr-electronics.com/pcm.html#product_tabs_technical_resources  
It is under "**Tech Resources**", named "**PCM Firmware [version number]**"  
Going back to the address, you should now select the "**CAN Interface**" section and the "**PCM**" section under that.  
![](https://RoboticsTeam4904.github.io/wiki/images/ctre-phoenix-install/framework-setup-online-interface.png)
Select the "**Update Firmware**" button on the bottom right corner, and a window like this should appear, with the "**Selected firmware file**" section empty:  
![](https://RoboticsTeam4904.github.io/wiki/images/ctre-phoenix-install/framework-setup-update-button.png)
Select "**Browse**" and the PCM firmware file you downloaded earlier, then hit "**Begin Update**".  
After the update is finished, the top of the page should have a bar that states that "the firmware update completed successfully.  If it says it has not updated successfully, check the "**Software Status**" to find the problem.  

If you want to test it, there is a section in this website, about a fourth of the page down with the header "**Test the Phoenix Install in Eclipse**":  
https://github.com/CrossTheRoadElec/Phoenix-Documentation#before-you-write-any-software  
There are more ways to test it that are included under that section.

