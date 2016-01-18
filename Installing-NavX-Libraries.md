**Time Required:** 5-10 minutes, depending on internet speed

**Prerequisites:** WPILib installed, via Eclipse

# 1. Downloading
You have two options for downloading the NavX libraries:
## Method I - Automatically
1. Download and run the auto-install script from http://www.t4904.xyz/wiki/files/navx/navxinstall.sh
2. Open `Terminal` and wait for the shell to load.
3. Run `$ sh /some/path/to/navxinstall.sh`, where the path leads to the downloaded `navxinstall.sh` script. You can type out (or navigate to) that path manually in the shell, or drag the script file into the Terminal window to have it automatically filled.
4. Press `Return` and continue to step two.
![Automatic install](http://www.t4904.xyz/wiki/images/navx/automatically.png)

## Method II - Manual
1. Open `Terminal` and wait for the shell to load.
2. Run each of the following lines in succession (although the order does not matter):
```bash
$ curl -o ~/wpilib/java/current/lib/navx.jar http://www.t4904.xyz/wiki/files/navx/navx.jar
$ curl -o ~/wpilib/java/current/lib/navx_frc.jar http://www.t4904.xyz/wiki/files/navx/navx_frc.jar
$ curl -o ~/wpilib/java/current/ant/build.properties http://www.t4904.xyz/wiki/files/navx/build.properties
```
3. When the downloads are finished, continue to step two.

# 2. Installing
// TODO determine which files need to be added to classpath and config etc.