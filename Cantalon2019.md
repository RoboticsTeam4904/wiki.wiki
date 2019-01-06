**Prerequisites:** [Have WPILib, VSCode, and the basic FRC Tools Installed.](http://wpilib.screenstepslive.com/s/currentCS/m/getting_started/l/999999-installing-c-and-java-development-tools-for-frc)

**Time Required:** ~ 5 minutes, depending on internet speed

## Setting up CTRE Phoenix in VSCode for MacOS for a specific project.

In 2017, the TalonSRX motor controller, CANTalonSRX, was removed from WPILib and added to the CTRE Toolkit. In 2019, the installation method changed for VSCode. In order to program the talons on the robot, you must install CTRE Phoenix.

1. Navigate to the CTRE Phoenix install page [here](http://www.ctr-electronics.com/control-system/hro.html#product_tabs_technical_resources). ![CTRELib](images/cantalon2019/ctrelib.png)
2. Click on the `CTRE Phoenix Framework (No Installer) package 5.12.0 (.zip)` to download CTRE Phoenix for a non-Windows OS (The highlighted link in the image below). ![ Download the no Installer version](images/cantalon2019/installerLink.png)
3. Extract the downloaded .zip file. After doing so, you should have a folder in your downloads that looks like the image below (ignore version number). ![ CTRELib Structure](images/cantalon2019/downloads.png)
4. Copy the `vendordeps` folder into `~/frc2019`, or wherever you installed `frc2019`. If you already have a `vendordeps` folder in `frc2019`, drag `Pheonix.json` from the newly-downloaded `vendordeps` into your existing `vendordeps` folder.
![ Vendordeps Installed](images/cantalon2019/vendordeps.png)
5. Open up VSCode, open up your project, and right click `build.gradle`. Then, click `Manage Vendor Libraries`.
![ Libraries ](images/cantalon2019/libraries.png).
6. Click `Install New Libraries`. Then, select `CTRE-Pheonix`, then click `OK`.
![ Hit OK ] (images/cantalon2019/verify-6.png)

Congratulations, you have installed Cantalon for WPILib in your project!