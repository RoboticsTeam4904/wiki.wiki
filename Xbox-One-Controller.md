### Requirements
**Time Required:** 5-10 minutes

**Prerequisites:** Robot code ready to rumble

### Table of Contents

i. [Setting up the Xbox One Controller](#setup)

ii. [Xbox Controller Methods](#methods)

<a name="setup"></a>
## I. Setting up the Xbox One Controller
1. Import `edu.wpi.first.wpilibj.XboxController` and `edu.wpi.first.wpilibj.GenericHID.*` GenericHID handles `Hand.kLeft` and `Hand.kRight` along with types of rumbling
2. Initialize the controller with `public XboxController xbox = new XboxController(port);` (default port is 1)
3. Now you can get input from the Xbox One controller plugged into the driver station.

<a name="setup"></a>
## II. Xbox Controller Methods
1. `getAButton()`, `getBButton()`, `getXButton()`, `getYButton()`, `getBackButton()` and,  `getStartButton()` all return true if the button if depressed and false otherwise.
2. `getBumper(Hand hand)` and, `getStickButton(Hand hand)` take a hand (`Hand.kLeft` or `Hand.kRight`) and return true if it's depressed and false otherwise.
3. `getX(Hand hand)`, `getY(Hand hand)`, and `getTriggerAxis(Hand hand)` all take a hand and return a value indicating an amount of movement from zero. `getX()` gives between -1 and 1, -1 is left and 1 is right. `getY()` gives **-1 for up and 1 for down.** `getTriggerAxis()` gives 1 if depressed and 0 if untouched, values in between are included. (note `getTrigger()` returns false all the time)
4. `getPov(int pov)` takes a pov id (0 for our controller) and returnes the dpad direction in 45 degree increments, 0 for up, 45 for up-right, 90 for right, etc. It returns -1 for a default postion.
