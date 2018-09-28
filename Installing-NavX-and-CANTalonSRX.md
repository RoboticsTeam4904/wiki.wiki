*Note: Commands prefixed with `$` should be copied/typed without that symbol. It only serves to show that the command should be run in a shell.*

**Prerequisites** : [Eclipse installation](Installing-Eclipse-and-Command-Line-Tools-(via-Homebrew))  

**Time Required:** 5 - 20 minutes, depending on internet speed

### Table of Contents
- [I. Setting up CTRE Phoenix in Eclipse](#i-setting-up-ctre-phoenix-in-eclipse)
- [II. Setting up navX-MXP in Eclipse](#ii-setting-up-navx-mxp-in-eclipse)

<a name=phoenix></a>
## I. Setting up CTRE Phoenix in Eclipse

In 2017, the TalonSRX motor controller, CANTalonSRX, was removed from WPILib and added to the CTRE Toolkit. In order to program the talons on the robot, you must install CTRE Phoenix.

1. Navigate to the CTRE Phoenix install page [here](http://www.ctr-electronics.com/control-system/hro.html#product_tabs_technical_resources) ![CTRELib](images/cantalon/fullpage.png)
2. Click on the CTRE Phoenix Framework (No Installer) package 5.7.1.0 (.zip) to download CTRE Phoenix for a non-Windows OS (The highlighted link in the image below). ![ Download the no Installer version](images/cantalon/installerLink.png "Download link" )
3. Extract the downloaded .zip file. After doing so, you should have a folder in your downloads that looks like the image below (ignore version number). ![ CTRELib Structure](images/cantalon/CTREthingy.png)
4. Move the CTRE Phoenix Java directory into your WPILib user directory by running the command below. Replace the `<versionnumber>` with the version number of the CTRE Phoenix you installed (5.8.1.0 as of September 2018) : `cp -r ~/Downloads/CTRE_Phoenix_FRCLibs_NON-WINDOWS_v<versionnumber>/java ~/wpilib/user`
5. To make eclipse recognize the library, you need to add it to your project buildpath. To do this, right click on one of your eclipse projects, select `Build Path --> Configure Build Path`.
![ `Build Path --> Configure Build Path`](images/cantalon/configurebp.png)
6. Navigate to the `Libraries` tab. Select `Add External JARS`, navigate to your `~/wpilib/user/java/lib/` directory, and select `CTRE_Phoenix.jar`. 
![ CTRE_Phoenix.jar](images/cantalon/openingjar.png)
7. Add the `CTRE_Phoenix_sources.jar` with the same process described in step 6.
8. Hit `Apply and Close` to save your modified build paths.

<a name=navx></a>
## II. Setting up navX-MXP in Eclipse

In 2017, the source code of the navX, an imu (inertial measurement unit), was removed from WPILib and moved to KauaiLabs, which creates navXs. To program the navX or use code that mentions the navX, you need to install navX-MXP.

1. Navigate the navX-MXP install page [here](https://www.pdocs.kauailabs.com/navx-mxp/software/roborio-libraries/java/) ![ navX site](images/navx/navXPage.png)
2. Click on the cross platform library package to download navX code for Mac (the highlighted link below). ![ navX Download Link](images/navx/navXLink.png)
3. Extract the .zip file.
4. Move the contents of `navx-mxp-libs/roborio/java` to your WPILib java user directory with the following command. This way, all of your imported libraries are in the same place. `cp -r ~/Downloads/navx-mxp-libs/roborio/java ~/wpilib/user/`
5. Just like we did for CTRE Phoenix, we need to configure our build path to add navX source code.  To do this, right click on one of your eclipse projects, select `Build Path --> Configure Build Path`.
![ `Build Path --> Configure Build Path`](images/cantalon/configurebp.png)
6. Select `Add External JARS`, navigate to your `~/wpilib/user/java/lib/` directory, and select `navx_frc.jar`. 
7. Hit `Apply and Close` to save your modified build paths.

Congratulations, you have installed all third party software for WPILib! You are ready to program with Java and WPILib!