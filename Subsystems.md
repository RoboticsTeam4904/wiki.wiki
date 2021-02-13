## What are subsystems?

**Subsystems** are objects that represent physical components in the robot, with methods/subclasses that programmatically define their functionality. Some examples, include the [`Motor`](https://github.com/RoboticsTeam4904/standard/blob/master/subsystems/motor/Motor.java), which contains fundamental motor functionality, and various [chassis subsystems](https://github.com/RoboticsTeam4904/standard/tree/master/subsystems/chassis). Depending on the year, some of the subsystems that we may need to implement include elevators, arms, and other robot systems that vary based on the game.

## Creating a subsystem

All custom subsystems extend the [`SubsystemBase`](https://first.wpi.edu/FRC/roborio/release/docs/java/edu/wpi/first/wpilibj2/command/SubsystemBase.html) class in the WPILib library, which contains a constructor method and other methods that define the name and subsystem of the custom subsystem.  Each custom subsystem file will be one of:
- an abstract class containing methods that need to be implemented by other subsystems
- a class extending an abstract subsystem (that eventually implements `SubsystemBase`) implementing required methods.

For example, consider the [`PositionSensorMotor`](https://github.com/RoboticsTeam4904/standard/blob/master/subsystems/motor/PositionSensorMotor.java) (extending [`SensorMotor`](https://github.com/RoboticsTeam4904/standard/blob/master/subsystems/motor/SensorMotor.java) > [`Motor`](https://github.com/RoboticsTeam4904/standard/blob/master/subsystems/motor/Motor.java) > [`SubsystemBase`](https://first.wpi.edu/FRC/roborio/release/docs/java/edu/wpi/first/wpilibj2/command/SubsystemBase.html)). The constructor of `PositionSensorMotor` requires a `MotionController`, and uses this controller to set position:
```java
Public class PositionSensorMotor extends SensorMotor {
    public PositionSensorMotor(String name, boolean isInverted, SpeedModifier speedModifier,
		MotionController motionController, SpeedController... motors) {
	super(name, isInverted, speedModifier, motionController, motors);
	setName(name);
    }
    …
    public void setPosition(double position) {
	motionController.setSetpoint(position)
    }
    …
}
```

## Built-in subsystems

### Motor

### Chassis