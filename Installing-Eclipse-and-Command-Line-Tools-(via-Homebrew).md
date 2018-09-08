**Time Required:** 5-20 minutes, depending on internet speed

Note: Commands prefixed with $ should be copied/typed without that symbol. It only serves to show that the command should be run in a shell.

## Installing via Homebrew
1. Make sure you have the Command Line Tools installed: `$ xcode-select --install`
2. Install [Homebrew](https://brew.sh).
3. Tap Caskroom: `$ brew tap caskroom/cask`
This prepares the Caskroom library for graphical applications.
4. Tap versions: `$ brew tap caskroom/versions`
5. Install Java 8, a requirement for Eclipse for Java Development. ` $ brew cask install java8`
5. Now, install Eclipse like: `$ brew cask install eclipse-java`

Running that command will install Eclipse Neon for Java development, along with Java 8, which is required to launch and use Eclipse.

## Uninstalling via Homebrew
1. Run the following command to uninstall eclipse: `$ brew cask uninstall eclipse-java`
2. Run this command to uninstall java 8: `$ brew uninstall java8`.

