**Time Required:** 5-20 minutes, depending on internet speed

Note: Commands prefixed with $ should be copied/typed without that symbol. It only serves to show that the command should be run in a shell.

## Installing via Homebrew
1. Make sure you have the Command Line Tools installed: `$ xcode-select --install`
2. Install [Homebrew](https://brew.sh).
3. Tap Caskroom: `$ brew tap caskroom/cask`
4. Tap the Homebrew repo repository: `$ brew tap RoboticsTeam4904/BotBrew`
5. Now, install Eclipse like: `$ brew cask install eclipse-neon-java`

Running that command will install Eclipse Neon for Java development, along with Java 8, which is required to launch and use Eclipse.

## Uninstalling via Homebrew
1. Run the following command: `$ brew cask zap eclipse-neon-java`

