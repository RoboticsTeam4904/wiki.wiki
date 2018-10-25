# WPILib Basics: Using WPILib for Robot Code

WPILib is the official robotics software library for FRC. On Team 4904, we use WPILib for most robot related code, except for computer vision. Additionally, we have created higher level classes that extend and implement WPILib classes, making them easier to use. We use WPILib with Java, so if you need a refresher on Java, check out [this](Java-Fundamentals) before you continue. Feel free to check out as much or as little as you need to gain a further understanding of WPILib.

> **Note**: Even though they are mentioned as motors in this guide just for simplicity's sake, we are using motor controllers to set motor speeds.

## Table of Contents
- [WPILib Basics: Using WPILib for Robot Code](#wpilib-basics-using-wpilib-for-robot-code)
    - [Table of Contents](#table-of-contents)
    - [Important Classes](#important-classes)
        - [Command](#command)
            - [initialize](#initialize)
            - [execute](#execute)
            - [isFinished](#isfinished)
            - [end](#end)
            - [interrupted](#interrupted)
        - [CommandGroup](#commandgroup)
            - [addParallel](#addparallel)
            - [addSequential](#addsequential)
        - [Subsystems](#subsystems)
    - [Important Files](#important-files)
        - [RobotMap](#robotmap)
        - [Robot](#robot)
        - [Nathan Gain](#nathan-gain)
        - [Default Operator](#default-operator)
    - [Standard](#standard)
        - [Motors](#motors)
        - [Solenoids](#solenoids)
        - [CANEncoder](#canencoder)
        - [Chassis](#chassis)
    - [Challenges](#challenges)

## Important Classes

There are a couple of important classes that we use directly from WPILib. The most commonly used are Command, CommandGroup, Solenoids, and Subsystems.

### Command

As you can guess, the `Command` class is used to create commands to move parts of the robot. Let's use an example from 2018 Code to explain some of its features:

    public class IndexerGrabberSet extends Command {
        protected final boolean clasped;

        public IndexerGrabberSet(boolean clasped) {
            super(clasped ? "IndexerGrabberClasp" : "IndexerGrabberRelease");
            requires(RobotMap.Component.rollyBOI.grabber);
            this.clasped = clasped;
        }

        @Override
        protected void initialize() {
            RobotMap.Component.rollyBOI.grabber.set(clasped);
        }

        @Override
        protected boolean isFinished() {
            return false;
        }
    }

In this example, `IndexerGrabberSet` is a class that extends the `Command` class, so it inherits the features of Command. In the constructor, it is given a boolean `clasped`, which specifies whether or not the Indexer should be clasped or not. The constructor invokes the constructor of the `Command` class, which gives the command a name. All Commands must be given names for debugging purposes. The `Command` then `requires` `RobotMap.Component.rollyBOI.grabber`, a subsystem. This interrupts all other processes using parts of the subsystem and then runs. `requires` is typically used with commands, because many commands cannot be run with other commands (motors can break is subsystems aren't required). Finally, the inputted boolean is set to the variable in the class.

`IndexerGrabberSet` then overrides the `initialize` and `isFinished` methods of `Command`. These are two of the five essential methods of the `Command`.

#### initialize

The code inside the `initialize` method is run when the command is initialized. In `IndexerGrabberSet`, the `grabber` piston is set to the `clasped` position. 

#### execute

Code inside the `execute` method is continuously run until the command is interrupted or finishes. It is not overridden in `IndexerGrabberSet`, so nothing is repeatedly done with this command.

#### isFinished

The `isFinished` method returns a boolean that determines if the command has finished what it is supposed to do. In the case of `IndexerGrabberSet`, it is set to `false`, meaning that the command shouldn't finish. However, because all of the actuator code is in the `initialize` method, the pistons, in this case, stay idle, meaning that they do not move, after the code is run.

#### end

The code in the `end` method is run when the command finishes naturally, meaning that the [isFinished](#is-Finished) method returned `true`. 

#### interrupted

The code in the `interrupted` method is run when the command is canceled. By default, the interrupted method calls the [end](#end) method, but we often change this (because we want the command to behave differently when canceled and naturally finished).

### CommandGroup

To create a routine of multiple [Commands](#Command), use the class `CommandGroup`. Just like Commands, they are constructed with a name so we can keep track of them while debugging. Let's look at an example:

    public class FloorioOuttake extends CommandGroup {
        public FloorioOuttake() {
            requires(RobotMap.Component.floorIO);
            addParallel(new SingleOp(() -> RobotMap.Component.floorIO.piston.set(FloorIO.LOWERED)));
            addSequential(new WaitCommand(FloorIO.OUTTAKE_ROLLER_DELAY_SEC));
            addParallel(new MotorConstant(RobotMap.Component.floorIO.roller, FloorIO.OUTTAKE_SPEED));
        }
    }

All of the action of a `CommandGroup` goes on in the constructor. Like [Commands](#Command), `CommandGroups` can require subsystems that they need to use in order to run. The `CommandGroup` then stages three commands to be run using two methods: [addParallel](#add-Parallel) and [addSequential](#addSequential).

#### addParallel

When commands are instantiated with the `addParallel` method, subsequent commands are started simultaneously, even if the command created has not finished. This is used when it is ok to run two commands at the same time. In `FloorioOuttake`, we can set the state of the piston and wait for a bit at the same time, because they don't conflict with each other and so we can ensure that the third command runs after a set amount of time after the start of the first command.

#### addSequential

`addSequential` does the opposite of `addParallel`. When commands are instantiated with the `addSequential` method, subsequent commands are started when the created command ends. This is used when we want one command to be executed after the other one finishes, oftentimes because the commands utilize the same [subsystem](#subsystems). In `FloorioOuttake`, we don't want the motor to be set to the speed specified while the `waitCommand` is running, because then we aren't waiting for anything. To ensure that we are waiting for a set amount of time, the `waitCommand` is instantiated with `addSequential`, so the motor is set after the `waitCommand` ends.


### Subsystems

Subsystems represent major parts of the Robot. Examples include a robot claw or drivetrain.

A good example is the `Floorio` class from FIRST Steamworks.

    public class FloorIO extends Subsystem {
        public final Motor roller;
        public final DoubleSolenoid piston;
        public static final DoubleSolenoid.Value LOWERED = DoubleSolenoid.Value.kReverse;
        public static final DoubleSolenoid.Value RAISED = DoubleSolenoid.Value.kForward;
        public static final double INTAKE_SPEED = -0.55;
        public static final double OUTTAKE_ROLLER_DELAY_SEC = 0.1;
        public static final double OUTTAKE_SPEED = 0.5;
        public static final double SECURE_GEAR_SPEED = -1;
        public static final double SECURE_GEAR_TIME_SEC = 1;

        public FloorIO(Motor roller, DoubleSolenoid piston) {
            this.roller = roller;
            this.piston = piston;
        }

        @Override
        public void initDefaultCommand() {
            setDefaultCommand(new FloorioTransport());
        }
    }

The subsystem contains all important information about the component, in this case, the `Motor roller`, the `DoubleSolenoid piston`, and some constants. 

The most important part of the subsystem is the `initDefaultCommand` method, which runs on the instantiation of the subsystem. Using the `SetDefaultCommand` method, we can set the default command of the subsystem, which is what it does when no other [Command](#Command) requires it. In the case of `Floorio`, the default command is `FloorioTransport`, which sets `Floorio` to a certain position. All in all, use the `Subsystem` class to encapsulate motors, solenoids, etc. that make up a major part of the robot.

<a name=important-files></a>
## Important Files

### RobotMap

As the name implies, RobotMap is where physical ports for motors, solenoids, etc. get mapped to our code representations of them. We use these code versions of motors to instantiate the [Subsystems](#Subsystems) that we have created, and use them for commands that we use them with. Once we understand how to create [motors](#Motors) and [solenoids](#Solenoids), RobotMap should make more sense. Checkout one of our RobotMaps from a previous year [here](https://github.com/RoboticsTeam4904/2017-Code/blob/master/src/org/usfirst/frc4904/robot/RobotMap.java).

### Robot

`Robot.java` is what actually runs on the robot during competition. All code run on the robot (excluding vision) is somehow referenced in `Robot`. `Robot` has methods that run during every part of the match, from `autonomousInitialize` to `teleopExecute`. 

In `Robot` we:
- Instantiate the Driver and Operator classes
- Choose the Autonomous routine we will use in the match
- Allow the robot to be driven by the Driver when the Teleoperated period starts
- Keep track of robot speed and report it on Driver Station
- Anything else that we run on the robot

### Nathan Gain

The `Nathan Gain` class is where all the Xbox bindings for the Driver are stated. This allows the Driver to just push a button and move the robot, or change gear (using the solenoid). We also configure the driving scheme the driver wants.

> **Note**: The class is named after the first Driver of the team's robot

The most important part of the class is the `bindCommands` method, which binds commands in our codebase to buttons and sticks on the Xbox. Checkout 2018's Driver code [here](https://github.com/RoboticsTeam4904/2017-Code/blob/master/src/org/usfirst/frc4904/robot/humaninterface/drivers/NathanGain.java).

### Default Operator

The `DefaultOperator` class has a similar function to the `Driver` class. In `DefaultOperator`, we bind commands to the operator's joystick. These commands relate to the mechanisms on our robot. For example, in 2018, the operator controlled the movement of the robot's arm. Check out 2018's Default Operator code [here](https://github.com/RoboticsTeam4904/2017-Code/blob/master/src/org/usfirst/frc4904/robot/humaninterface/operators/DefaultOperator.java).

## Standard

The 4904 Standard library contains all of our multi-year (reusable) code. The code in Standard is very game independent and contains code for different types of motors, subsystems, sensors, etc.

### Motors

The `Motor` class is a creates a [subsystem](#Subsystems) of motor controllers. We use the `Motor` subsystem for all code with motors because of the subsystem functionality (it has a default command). Below is the creation of a `Motor`.

    Component.leftWheel = new Motor("LeftWheel", true, Component.leftWheelAccelerationCap,
                new CANTalonSRX(Port.CANMotor.leftDriveA), new CANTalonSRX(Port.CANMotor.leftDriveB));

In this case, `leftWheel` represents the motors of the left side of the robot. The `Motor` class takes in a name, which is usually the same as the variable name.

In this case, it takes in a `SpeedModifier` `leftWheelAccelerationCap`, which limits the speed of the motors. 

Finally, the `Motor` class itself allows for as many motors as needed. In this case, we pass it two motors, which we make using the `CANTalonSRX` class (from WPIlib). The `CANTalonSRX` class takes in a motor port.

### Solenoids

Although the `DoubleSolenoid` class is provided by WPILib, we have written a wrapper class, `PCMPort`, that makes creating a solenoid (in code) easier. The construction of solenoids takes place in [RobotMap](#RobotMap).

    public static class Pneumatics {
                public static final PCMPort shifter = new PCMPort(1, 0, 1); 
                public static final PCMPort rollyBOIGrabber = new PCMPort(1, 7, 6); // clasp, release
            }

The construction of the `PCMPort` takes in three values: the pneumatics board the solenoid is attached to (usually either 0 or 1), and the forward and reverse ports. 

Then, in the `RobotMap` method, the `PCMPort` can create a solenoid and can be assigned to a variable as so.

    Component.rollyBOIGrabber = new RollyBOI.Grabber(Port.Pneumatics.rollyBOIGrabber.buildDoubleSolenoid());

The `PCMPort` class has a method called `buildDoubleSolenoid`, which creates a `DoubleSolenoid` from the port. This `DoubleSolenoid` is then used to create a grabber and is assigned to a variable.

### CANEncoder

An encoder tracks the movement of motors. There are two types of encoders, absolute and incremental encoders. We use incremental encoders because they can be used to track the position, speed, and acceleration of motors. Instantiating an encoder is similar to creating a motor. Usually, encoders are instantiated with a name and a port id, as shown.

    CANEncoder armEncoder = new CANEncoder("ArmEncoder", Port.CAN.armEncoderPort)

The CANEncoder has the name "ArmEncoder" and is set to the port that the field `Port.CAN.armEncoderPort`, which is set earlier in RobotMap.

### Chassis

Depending on the drivetrain that design creates, we create different code representations of the drivetrain. Typically, our robot uses [West Coast Drive](https://www.chiefdelphi.com/forums/showthread.php?t=70334), so we represent this in code with the `TankDriveShifting` class. In [RobotMap](#RobotMap), we instantiate it as follows:

    Component.chassis = new TankDriveShifting("2018-Chassis", Component.leftWheel, Component.rightWheel, Component.shifter);

Like other Subsystems, it is instantiated with a name so we can keep track of it while debugging. We also need to give it two `Motor`s, and a `SolenoidShifters` instance, which is a solenoid that is used in the drivetrain. 

## Challenges

Congratulations! You now know how to use many of the essential classes of WPILib. If you have any questions, feel free to reach out to any experienced programming members, or discuss it with your friends.

 To test your knowledge, you can check out code from the previous year and try to understand what is happening, and if you're in the mood, add some documentation! ([2017-Code](https://github.com/RoboticsTeam4904/2017-Code), [2018-Code](https://github.com/RoboticsTeam4904/2018-Code)) You can also delve deeper into WPILib by checking out their source code because it goes into more depth than we did here. 

