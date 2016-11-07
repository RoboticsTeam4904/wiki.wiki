### a.k.a. The `IterativeRobot` Class and the *init/periodic* Pattern
<hr>

**Prerequesites**: Eclipse installation, WPILib plugin, proficient knowledge of Java class structure and inheritance

## Create an `IterativeRobot` Template
<details markdown>
<summary>Learn how to create a robot program project from the `IterativeRobot` template. </summary>

1. Open Eclipse.
2. Select *File &rarr; New &rarr; Other...*
    ![Select a Wizard](images/select_wizard.png)
3. Then, in the popup window (shown above), select *WPILib Robot Java Development &rarr; Robot Java Project* and click "Next >". Make sure NOT to select the example project, or any other one except "Robot Java Project". While these are fine templates for other projects, this tutorial assumes that you've selected "Robot Java Project".
    ![New Robot Java Project Screen](images/new_robot_project.png)
4. In the "Project Name" field, type a name you'd like to give you project. The one in the picture below is called "FirstRobotEver". Remember to use only letters and numbers: no spaces or special characters.
5. Make sure that the Package value reads "org.usfirst.frc.team4904.robot". If it doesn't, find a senior programmer to help you configure your Eclipse configuration.
6. Under Project Type, select "Iterative Robot". This is a template that will help you to create a simple robot program.
7. Click "Finish."
8. Now, on the left of the main Eclipse window, there appears a panel called "Package Explorer". This list will show you all the different projects you've created yourself as well as those you've imported from other sources (like the team's repositories). You should see your new project in that list (mine's called `FirstRobotEver`) accompanied by a *disclosure triangle* (little grey triange pointing towards the name of the project). If you've used Eclipse before (like I have), you may have more than one project there.
10. Click on the disclosure triangles to reveal `FirstRobotEver` &rarr; `src` &rarr; `org.usfirst.frc.team4904.robot`.

	<img alt="First Robot Ever" src="images/first_robot_ever_hierarchy.png" height="300px" />
11. Open `Robot.java` (double-click).
</details>

## Basic Structure of an `IterativeRobot`

The file that was generated from the template has a fair amount of boilerplate code: stuff that will be convenient for bigger projects, but not essential for your initial understanding.

The basic structure of the Robot class, however, is as follows: (make sure to read the code comments—that's where all the explanation is!)

```java
package org.usfirst.frc.team4904.robot;

import edu.wpi.first.wpilibj.IterativeRobot;

public class Robot extends IterativeRobot {
    public void robotInit() {
    	/* The robot code has started up.
    	   This code will run once per robot run, which happens
    	   after every deploy or time the robot turns on/is restarted.
		   You should initialize the entire robot here.
		*/
    }
    
    public void autonomousInit() {
    	/* The autonomous period has started.
    	   This code will be run once at the
    	   start of autonomous mode.
    	*/
    }

    public void autonomousPeriodic() {
    	/* The robot is running autonomous mode.
    	   autonomousInit() has already been called.
    	   WPILib will receive updates from the driver station
    	   (including joystick and controller positions, although
    	   these are only relevant in teleop mode) roughly every
    	   20 milliseconds; this code will be run after each update
    	   while in autonomous mode.
    	*/
    }
    
    public void teleopInit() {
    	/* The teleoperated period has started.
    	   This code will be run once at the
    	   start of autonomous mode.
    	*/
    }
    
    public void teleopPeriodic() {
    	/* The robot is running in teleoperated mode.
    	   This code is run after each driver station update
    	   (~20ms, just like autonomous periodic), but when the
    	   robot is in teleop mode.
		*/
    }
    
    public void testInit() {
    	/* The teleoperated period has started.
    	   This code will be run once at the
    	   start of autonomous mode.
    	*/
    }
    
    public void testPeriodic() {
    	/* The robot is running in test mode.
    	   This code is run after each driver station update,
    	   like teleopPeriodic and autonomousPeriodic, but
    	   when the robot is in test mode.
    	*/
    }
}
```

#### Gamemodes
As you might have noticed, there are four distinct game modes, three of which are represented in the code block above here. They are: **AUTONOMOUS**, **TELEOP** (short for teleoperated), **TEST**, and the one which was not managed by the code above—**DISABLED**. DISABLED mode is different from the other modes in that the robot is not allowed and (more or less) cannot move when it is disabled. This is for safety reasons and convenience reasons—when working on a robot—you won't want the possibility that some malfunction might cause injury or other damage, but you also won't want to have to shut it down every time you touch it.

#### Initialization Handler Methods
For each game mode (disabled not shown in the code), you may define a method on your IterativeRobot subclass with the signature `public void {gamemode}Init();` where `{gamemode}` is any of the gamemode names (like 'autonomous', 'teleop', 'test', and 'disabled'). For example, the test initialization function would be called `testInit()`. This method will, as described in the code sample, be called by the VM (the manager that runs the robot code) ONCE each time the robot enters that mode. This is where you'll want to set up the robot for that mode, or **init**ialize it.

#### Periodic Handler Methods
Similarly, you may define a method `public void {gamemode}Periodic();` where `{gamemode}` is any of the gamemode names (like 'autonomous', 'teleop', 'test', and 'disabled'). For example, the teleoperated periodic function would be called `teleopPeriodic()`. This method will be called by the VM **periodic**ally, about every 20ms (when a driver station update is received). The code inside this function (known as its method body or implementation) will effectively run in a loop until the robot changes modes.

#### Note on Terminology
There are certain "events" that occur in the robot code. These events, like initializing gamemodes and periodic gamemode updates, comprise the lifecycle. You can refer to the above functions like `teleopPeriodic()` and `autonomousInit()` as "handler methods," because they handle such events. Event handlers are a common pattern in software engineering, and you'll see them appear in many code bases throughout your programming career.


It's important to understand this pattern (the methods described in this document) as the basis of all of our FRC robot programs. Even though the classes you encounter in our yearly robot code may not match `Robot.java` exactly, they still have `IterativeRobot` at their core, just organized in a different way. Additionally, you'll see the *initializer/periodic* pattern appear again but in a different context when you start writing command-based robot programs.

## Review:

1. <details>
	<summary>_In order to **run a piece of code** once when the **teleoperated period** starts, what method should it be placed in?_</summary>
	<hr>
	The code should be placed in the body of `teleopInit()`, like this:
	
	```java
	...
	public class Robot extends IterativeRobot {
	...
	    public void teleopInit() {
	        // codez goes here
	    }
	...
	}
	```
	
	If you find this confusing, try re-reading the *Initialization Handler Methods* section.
	<hr>
	</details>
2. <details>
	<summary>_In order to **loop a piece of code** during the **autonomous period**, what method should it be placed in?_</summary>
	<hr>
	The code should be placed in the body of `autoPeriodic()`, like this:
	
	```java
	...
	public class Robot extends IterativeRobot {
	...
	    public void teleopInit() {
	        // codez goes here
	    }
	...
	}
	```
	
	If you find this confusing, try re-reading the *Periodic Handler Methods* section.
	<hr>
	</details>
3. <details>
	<summary>_I have a line of code that prints a welcome message to the logfile: `System.out.println("Good day.");` What event handler method should I put it in so that it happens at the beginning of the robot program?_</summary>
	<hr>
	The code should be placed in the body of `robotInit()`, like this:
	
	```java
	...
	public class Robot extends IterativeRobot {
	...
	    public void robotInit() {
	        System.out.println("Good day.");
	        ...
	    }
	...
	}
	```
	<hr>
	</details>