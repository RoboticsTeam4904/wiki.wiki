# Git Essentials : Guide to using Git and Github on Team 4904

FRC Team 4904 uses Git to manage its code workflow. To use Git effectively with Github on the team, you need to understand a couple useful features of git. This tutorial will explain what git and Github are, some common commands to use with them.

## Table of Contents
- [Git Essentials : Guide to using Git and Github on Team 4904](#git-essentials--guide-to-using-git-and-github-on-team-4904)
    - [Table of Contents](#table-of-contents)
    - [Setting up Git and Github](#setting-up-git-and-github)
    - [What is Git?](#what-is-git)
    - [What is Github?](#what-is-github)
    - [Commonly used Git Commands](#commonly-used-git-commands)
        - [Git Clone](#git-clone)
        - [Git Status](#git-status)
        - [Git Log](#git-log)
        - [Git Checkout](#git-checkout)
        - [Git Pull](#git-pull)
        - [Git Add](#git-add)
        - [Git Reset](#git-reset)
        - [Git Commit](#git-commit)
        - [Git Push](#git-push)
    - [Contribution Process](#contribution-process)
            - [Later Steps](#later-steps)


<a name="installation"></a>
## Setting up Git and Github

1. Make sure you have [homebrew](https://brew.sh/) installed.
2. Run the following command : `$ brew install git`
3. Set your Git username (it is used to identify who commits what): `git config --global user.name "<Your_Username>"`
4. Make sure it is correctly set with : `git config --global user.name`
5. Set your Git email address, it should be the same as the email you used to create your Github account (so your commits get attributed to you on Github) : `git config --global user.email "<your_email_address@something>"`
6. Make sure it is correctly set with : `git config --global user.email`

> **Note**: The `<Your_Username>` and `<your_email_address@something>` should be replaced with your username and email address. Do not include the `<>`.

<a name="explanation"></a>
## What is Git?

Git is a Version Control System (VCS). What this means is that Git records multiple versions of your code. This way, other people that want to collaborate can **clone** a version of your code, **push** their changes on Git, and then you can **pull** their changes into your code. The previous versions of your codebase are stored in git as well. More specific details of contributing to Team 4904 code is [here](#IV.-Contribution-Process). Two important, commonly used features of git are branches, merges, and submodules. 

Every git repository has a master branch, which should contain working code that will be used on the robot. To add new code to robot code, you need to create another branch off of the master branch as seen [here](#git-checkout). This branch will be a copy of master that you can edit and [commit](#git-commit) to without fear of messing up master. Once the code is tested, we can begin merging the branch back into master. 

Merges are quite self-explanatory. A merge of branch A into branch B puts all of branch A's unique features into branch B. After a merge of a non-master branch into master, Team 4904 deletes the non-master branch (its code is already in master). 

Finally, we use submodules, which are git repositories inside of git repositories for reusable code because they are included in many other repositories. This includes the entire standard library for robot code, LogKitten (the logger), and some vision code. Git allows you to concurrently update both the submodule and the encompassing repos if setup [correctly](#Git-Clone).

<a name="features"></a>
## What is Github?

Github is free git repository web hosting service. Team 4904 uses Github to publish our code publicly. Because of FRC policy that mandates that you can only use premade code that is publicly made available, all of our Github repositories are public. We use many features of Github, including organizations, pull requests, and wikis (what you're reading right now).

Organizations allow us to regulate who can contribute and pull code from our repositories and wikis. In order to contribute to Team 4904 repositories, you need to be a part of the organization. We can also regulate who can contribute to different repositories. Checkout more on Github organizations [here](https://blog.github.com/2010-06-29-introducing-organizations/).

Pull Requests make merging branches into other branches easy. In most cases, we use pull requests to merge non-master branches into the master branch of a repository. You can create a pull request by clicking the `New Pull Request` button on a Github repository webpage. 
![Making a New Pull Request](images/git-essentials/open-pr.png)

When you create a pull request, you should request a review of your pull request from your subteam leaders (and any other team members if you want) by clicking on `Reviewers`. Reviewers will look at modified code and suggest any modifications in their code review. After a couple cycles of reviewing and fixing code, you will be able to merge your code.
![Adding Reviewers](images/git-essentials/reviewers.png)

Finally, we use Github Wikis to create guides and present research. For example, our wiki has instructions on how to setup eclipse and java on your computer. The writing you are reading now is part of the wiki as well!

<a name="common-commands"></a>
## Commonly used Git Commands

Here are some commonly used Git commands and how to use them.

### Git Clone

Git Clone creates a copy of a remote repository in the directory you run it in. It is recommended to use it with the `--recurse-submodules` flag to clone all submodules (git repos in git repos) as submodules, not as normal directories (with no git history, other git features). Checkout the official documentation [here](https://git-scm.com/docs/git-clone).

Usage: 

    git clone --recurse-submodules <git url>

Example: 

    git clone --recurse-submodules https://github.com/RoboticsTeam4904/2018-Code.git

The example clones Team 4904's 2018 Robot Code onto your computer.

### Git Status

Git Status informs you of edited files that you can stage for a commit. It also lets you know which files you have already staged for a commit (in case you want to reset them with [git reset](#git-reset)). Checkout the official documentation [here](https://git-scm.com/docs/git-status).

Usage:

    git status

### Git Log

Git Log shows you information about prior commits to a branch on a Git repo. It shows the commit hash (which can be used to go back to an older commit), the commit message, the author of the commit, and the date of the commit. Checkout the official documentation [here](https://git-scm.com/docs/git-log). 

Usage:

    git log

### Git Checkout

Git Checkout allows you to : (a) switch/create a branch of a repo, (b) go back to a version of the repo after a certain commit, (c) replace/add a file from another branch to the current branch. Checkout 😁 the official documentation [here](https://git-scm.com/docs/git-checkout)

Usage (checking out branches):

    git checkout <branch name>

If you wish to create a new branch, add the `-b` flag to the command above. 

Usage (checking out old version of code):

    git checkout <commit hash>

You can get the commit hash from the results of [git log](#git-log)

Usage (checking out other files):

    git checkout <branch name> <path/to/file/file.java>

Example:

    git checkout master src/org/usfirst/frc4904/robot/Robot.java

This replaces my current `Robot.java` with the one from the master branch.

### Git Pull

Git Pull updates the local version of your repository (the code on your computer) with the version of the repository on Github. With Git Pull, if someone else edits the repository you are working on, you can pull their changes into your repository. Unfortunately, if the latest code edits the same lines of code that you are editing, you will be faced with a merge conflict. Now you must manually accept the changes that you want to keep (your code or the remote code), and then push that to Github. Checkout the official documentation [here](https://git-scm.com/docs/git-pull)

Usage:

    git pull

### Git Add 

Once you are ready to commit code changes to Github, you must add the files to stage them for a commit. If you want to stage all edited files, add the `-A` flag to the following command. Checkout the official documentation [here](https://git-scm.com/docs/git-add).

Usage:

    git add <path/to/file/file>

Example:

    git add .

This adds all edited file in the current directory (represented by `.`) to the commit. 

### Git Reset

Git reset can be used to: (a) remove files staged for a commit, (b) reset your local repository to an older commit. Checkout the official documentation [here](https://git-scm.com/docs/git-reset).

Usage (a):

    git reset <path/to/file/file>

This unstages an added file.

Usage (b):

    git reset --soft HEAD~<number of commits to go back>

This sets the HEAD of the git repository back by the number provided. It also saves the changes of the later commits (the ones skipped to go back to the older commit) in your working copy (local code), and has these changes staged (already added) for a commit. A more common usage of this case is:

Example:

    git reset --soft

This deletes all of your current changes and reverts back to the latest commit.

### Git Commit

Once you have staged the right files for a commit you can create the commit using the `git commit` command. On Team 4904, it is **mandatory** that you always add a `commit message` to your commits so people understand your changes. You can do so by adding the `-m` flag in the command (as shown in usage).

Usage:

    git commit -m "<message>"

### Git Push

Finally, after creating a commit, you need to push it to Github, where our code is hosted, so that other programmers can use it. This is done with the `git push` command. Checkout the official documentation [here](https://git-scm.com/docs/git-push).

Usage:

    git push

<a name="contribution"></a>
## Contribution Process

Once you are part of the Robotics Team 4904 Github organization, contributing to one of our Github repositories is easy thanks to git. Follow these steps.

1. Clone the desired git repository by running: `$ git clone --recurse-submodules <git url>`. The git url can be found by clicking on the green `Clone or download button` on a git repository page. ![Git Url](images/git-essentials/git-url.png). The `--recurse-submodules` flag clones git submodules as submodules instead of normal directories. This way, when you later pull changes to the repository you just cloned, you will also pull changes to the submodule.
2. Edit code on the right **branch**. All code edits must be made on non-master branches, and then pull requested into master once finished. This is to ensure that only working code is pushed to master. To go to the branch you want to make changes on, run : `$ git checkout <branch name>`. If the branch does not exist yet, add the `-b` flag to the command.
3. Once you have finished editing your code, you must add your edited files to a **commit**, which records the changes that you made to the repository. Once you push a commit to Github, other people on the team can pull your commit and make changes on top of it. To add files to your commit, run `$ git add <file name>` to add an individual file. If you want to add all edited files, add the `-A` flag to the command. Run `$ git status` if you need to check which files you are adding to the commit.
4. After adding your edited files to a commit, you must make the commit by running `$ git commit -m "<message>"`. The `-m` flag allows you to add a commit message to your commit describing the changes you are making. On Team 4904, commit messages are **mandatory**, because others cannot easily know what you are adding to the codebase without a helpful commit message.
5. Finally, you must push your changes to the Github respository you cloned. To do so, run `$ git push`, you will be prompted for your Github username and password (prompts only for first push). 

#### Later Steps

When working on a branch with multiple people, you will need to update your local code with their code using [git pull](#git-pull). 

Once you have successfully implemented and tested your code on the robot, you are ready to merge your branch into master. First, create a pull request of your branch into the master branch, and then assign your subteam leaders to review it. One or both of your subteam leaders will read through your code changes and suggest any additional edits. Once they deem your code acceptable to be merged into master, it will be merged to master!


