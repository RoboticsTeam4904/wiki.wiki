**Prerequesites:** A Git repository in which to initialize the submodule  
**Time Required:** 5-10 minutes

1. Choose a the directory in the Git repository to which you'd like add `standard`. If this is an Eclipse project, go into `src/org/usfirst/frc4904/` in order to match the standard library package structure.
2. Enter that directory.
3. Run the Git command: `$ git submodule add https://github.com/RoboticsTeam4904/standard.git`
4. Add these changes: `$ git add -A`.
5. Commit and push as you regularly would.

**NOTE:** _After adding submodules to a Git repository, you must clone future copies of it using the `--recurse-submodules` flag to the `git clone` command, or run `$ git submodule init && git submodule update` after cloning._

