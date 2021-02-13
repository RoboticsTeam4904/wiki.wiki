A command is one of the main structures used when writing robot code. It represents an action the robot can take using one or more subsystems. For example, there could be a command for the robot to drive forward or intake a game piece.
Commands have three states: initializing, executing, and ending.

(WIP, might move these into separate pages later)
# Command Groups
Command groups are used when multiple commands are run together. For example, an intake mechanism might require a roller spinning command and a piston closing command.

In a **SequentialCommandGroup**, the commands will be run in sequence: the next command in the group will only be run once the previous one finishes.

In a **ParallelCommandGroup**, all the commands in the group will be run at the same time, and the command group will only end once every command in it has finished.

In a **ParallelRaceGroup**, all the commands will be run at the same time, but the command group will end once the first command finishes, ending every other command in the group.

In a **ParallelDeadlineGroup**, all the commands will be run at the same time, and the command group will end once a specified command in the group finishes.

# Command Scheduler
The command scheduler is a class that manages all commands by checking if commands are ready to run and initializing them. The command scheduler is a singleton class, so it only has one global instance. To access it, use `CommandScheduler.getInstance()`

# Creating Commands