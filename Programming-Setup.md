*Note: Commands prefixed with `$` should be copied/typed without that symbol. It only serves to show that the command should be run in a shell.*

**Prerequisites** : Github account, git

**Time Required:** 20 - 40 minutes, depending on internet speed

### Table of Contents
- [I. Cloning the Repo](#i-cloning-the-repo)
- [II. Importing into Eclipse](#ii-importing-into-eclipse)
- [III. Configuring Java in Eclipse](#iii-configuring-java-in-eclipse)
- [IV. Setting up CTRE Phoenix and navX-MXP in Eclipse](#iv-setting-up-ctre-phoenix-and-navx-mxp-in-eclipse)

<a name="cloning"></a>
## I. Cloning the Repo

1. Open `Terminal` (or any shell) on your computer.
2. Use `cd` to navigate to the directory in which you'd like to make a copy of the repository.
3. Clone the 2018-Code repo as follows: 
```$ git clone https://github.com/RoboticsTeam4904/2018-Code.git --recurse-submodules```
It is essential that you include the `--recurse-submodules` flag, as the repository currently contains a git submodule, which is a separate git repository in a git repository. Once it has finished cloning, you may import it into Eclipse.

<a name="importing"></a>
## II. Importing into Eclipse

1. [Install Eclipse here](https://github.com/RoboticsTeam4904/wiki/wiki/Installing-Eclipse-and-Command-Line-Tools-(via-Homebrew)).
    * Because reasons (and a non-backwards compatible change to the plugin API), Eclipse OXYGEN will not work with the WPILib plugin. The linked instructions will have you install NEON, the previous version.
2. Open Eclipse.
3. When you are prompted to select a workspace, you can specify a location you choose. We recommend that you use the default location that is pre-filled (just press `Return` when prompted).
4. Wait for the IDE (Eclipse is an **I**ntegrated **D**evelopment **E**nvironment) to finish loading; the main welcome will become visible.
5. Select `File --> Import...`
![File --> Import...](http://roboticsteam4904.github.io/wiki/images/onboarding/file_import.png)
6. In the popup window, select from the menu `Git` and then `Projects from Git`. Click `Next`.
![Projects from git](http://roboticsteam4904.github.io/wiki/images/onboarding/projects_from_git.png)
7. Choose `Existing local repository` and click `Next`.
8. Select `Add` if the repository does not appear from the list.
* When presented with a new window, click `Browse` and navigate to the folder of the cloned repo. Click `Open`.
* Below, click the checkbox of the repo, and click `Finish`. Then, select it and hit `Next`.
* Select `Import existing Eclipse projects`. Again, hit `Next` and `Finish`. You should see the project on the lefthand panel of the window, under `Package Explorer`.
12. Click the disclosure triangle next to the repo's name in the `Package Explorer` to reveal its contents, and then do that same with `src` to show all of the robot code's packages.
![Package explorer](http://roboticsteam4904.github.io/wiki/images/onboarding/package_explorer.png)

<a name="configuring"></a>
## III. Configuring Java in Eclipse

1. Install the WPILib Plugin [here](https://github.com/RoboticsTeam4904/wiki/wiki/Installing-and-Updating-the-WPILib-Plugin)
2. In Eclipse, open the Eclipse preferences from the menu bar: Eclipse > Preferences...
3. From the choices on the left, select Java > Build Path > Classpath Variables.
4. In the right panel, you will need to configure your classpath variables (most likely, they will already be configured). These are the links between the robot code, that works on every computer, and the specific installation of WPILib that you have on your computer. Put differently, since the code talks about WPILib, you need to tell Eclipse where to find WPILib, since it exists on your computer system rather than bundled with the yearly robot code. (As always feel free to ask another programming subteam member/leader if you want further explanation about this.)
5. Using the `New...` button, add any of the entries below that you do not already see in the list. Important: you must replace `yourusername` in each of the entries below with your home folder name. If you don't know what this is, run the following command in your terminal: `$ echo $USER`
	<table >
		<tbody>
			<tr>
				<td><b>Name</b></td>
				<td><b>Path</b></td>
			</tr>
			<tr>
				<td>cscore</td>
				<td>/Users/yourusername/wpilib/java/current/lib/cscore.jar</td>
			</tr>
			<tr>
				<td>cscore.sources</td>
				<td>/Users/yourusername/wpilib/java/current/lib/cscore-sources.jar</td>
			</tr>
			<tr>
				<td>networktables</td>
				<td>/Users/yourusername/wpilib/java/current/lib/ntcore.jar</td>
			</tr>
			<tr>
				<td>networktables.sources</td>
				<td>/Users/yourusername/wpilib/java/current/lib/ntcore-sources.jar</td>
			</tr>
			<tr>
				<td>opencv</td>
				<td>/Users/yourusername/wpilib/java/current/lib/opencv.jar</td>
			</tr>
			<tr>
				<td>opencv.sources</td>
				<td>/Users/yourusername/wpilib/java/current/lib/opencv-sources.jar</td>
			</tr>
			<tr>
				<td>wpilib</td>
				<td>/Users/yourusername/wpilib/java/current/lib/WPILib.jar</td>
			</tr>
			<tr>
				<td>wpilib.sources</td>
				<td>/Users/yourusername/wpilib/java/current/lib/WPILib-sources.jar</td>
			</tr>
			<tr>
				<td>wpiutil</td>
				<td>/Users/yourusername/wpilib/java/current/lib/wpiutil.jar</td>
			</tr>
			<tr>
				<td>wpiutil.sources</td>
				<td>/Users/yourusername/wpilib/java/current/lib/wpiutil-sources.jar</td>
			</tr>
		</tbody>
	</table>
	
5. Press `OK`.
6. If you are prompted to rebuild the project, press `Yes`.

<a name="phoenix"></a>
## IV. Setting up CTRE Phoenix and navX-MXP in Eclipse

In 2018, WPI developers removed CANTalonSRX, a motor controller class, and navX, a  class for the corresponding imu (inertial measurement unit) from WPILib and moved them back to their third party developers. Follow the instructions [here](Installing-NavX-and-CANTalonSRX) to install libraries for both.







