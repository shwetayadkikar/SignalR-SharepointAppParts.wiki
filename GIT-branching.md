For this project I decided to maintain per feature branching. Usually the branching fashion is to have branch pattern like:

1. A Main or a Master branch that is the stable one (for production)
2. A DEV branch
3. A branch for staging environment

In per feature branching, a new branch is created for every major feature being deployed. I am trying this out in this project. I am creating Issues and corresponding branches for it. Messed up Issue #1 a #2 branch by hitting "sync" in VS' git extension. So all the branches look the same for now. But plan is to have a branch per issue I create in GIT.

So the check in pattern that I'll follow is:

1. Make changes in the DEV branch.
2. Once the current issue is completed check it in the dev branch. ('Commit' or 'commit and push'. DO NOT SYNC)
3. Create a new branch for the issue that was just completed from DEV branch as base.
4. Publish the new issue branch.
5. If Issues are not done, Go to 1 Else Go to 6
6. Merge DEV into Master. (Again do not sync. since Sync will sync up all the branches)

Added New folder for screenshots and other docs in Git:

1. In order to do this I created the folder inside git repo locally which contained the screenshots. But I did not want to add the folder as a part of the solution. VS git extension does not give me a way me to do that.
2. So in the VS git extension I went to branches and selected Open command line
3. Used command to add the folder (folder will be added to current selected branch in VS git extension. Looking for a way to add/commit to a specific branch)

    ``` git add <foldername>```

4. After this, I could see the folder to add in git extension of Visual studio. So I could commit and push from there or could continue using command line

Command to commit:

``` git commit```

Command to push (specific branch)

``` git push -u master```


   