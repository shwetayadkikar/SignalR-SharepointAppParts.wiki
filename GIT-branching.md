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
