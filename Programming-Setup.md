*Note: Commands prefixed with `$` should be copied/typed without that symbol. It only serves to show that the command should be run in a shell.*
### Table of Contents
i. [Cloning the Repo](#cloning)  
ii. [Importing into Eclipse](#importing)

<a name="cloning"></a>
## I. Cloning the Repo

1. Open `Terminal` (or any shell) on your computer.
2. Use `cd` to navigate to the directory in which you'd like to make a copy of the repository.
3. Run the clone command: 
```$ git clone https://github.com/RoboticsTeam4904/2017-Code.git --recursive```
It is essential that you include the `--recursive` flag, as the repository currently contains
Once it has finished cloning, you may import it into Eclipse:

<a name="importing"></a>
## II. Importing into Eclipse
1. [Install Eclipse here](https://github.com/RoboticsTeam4904/wiki/wiki/Installing-Eclipse-and-Command-Line-Tools-(via-Homebrew)).
    * Because reasons (and a non-backwards compatible change to the plugin API), Eclipse OXYGEN will not work with the WPILib plugin. The linked instructions will have you install NEON, the previous version.
2. Open Eclipse.
3. When you are prompted to select a workspace, you can specify a location you choose. We recommend that you use the default location that is pre-filled (just press `Return` when prompted).
4. Wait for the IDE (Eclipse is an **I**ntegrated **D**evelopment **E**nvironment) to finish loading; the main welcome will become visible.
5. Select `File --> Import...`
![File --> Import...](http://www.t4904.xyz/wiki/images/onboarding/file_import.png)
6. In the popup window, select from the menu `Git` and then `Projects from Git`. Click `Next`.
![Projects from git](http://www.t4904.xyz/wiki/images/onboarding/projects_from_git.png)
7. Choose `Existing local repository` and click `Next`.
8. Select `Add` if 2016-Code does not appear from the list.
9. When presented with a new window, click `Browse` and navigate to the folder of the cloned repo. Click `Open`.
10. Below, click the checkbox of the repo, and click `Finish`. You should see the project on the lefthand panel of the window, under `Package Explorer`.
11. Click the disclosure triangle next to the repo's name in the `Package Explorer` to reveal its contents, and then do that same with `src` to show all of the robot code's packages.
![Package explorer](http://www.t4904.xyz/wiki/images/onboarding/package_explorer.png)