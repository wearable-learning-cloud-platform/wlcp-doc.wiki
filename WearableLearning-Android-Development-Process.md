# WearableLearning Android Development Process

Development on the *WearableLearning Android app* is primarily driven by GitHub branch management. This wiki page provides information on the key git branches used for the WearableLearning Android app development and their, the development flow and processes followed for app development, and how to manage branches for local development.


## WearableLearning Android App Branches

There are three (3) main branches used for WearableLearning Android app development:

1. **master**

The *master* branch is the production-live branch. This means that the code on this branch is the *current version* of the app that is deployed live to users. As such, this branch should also be treated as the top-protected branch for development. All code pushed to this branch should have undergone review and testing through the *dev-test* and *dev-predeploy* branches (this is discussed more below).

2. **dev-predeploy**

The *dev-predeploy* branch is the *production-like* branch. This means that it is the branch closest to production quality as the *master* branch. All *tested* development code (from *dev-test*) are pushed to this branch prior to merging to the *master* branch to ensure that the code and new features introduced are stable and will not break the user-facing version in *master*. 

3. **dev-test**

The *dev-test* branch is the features testing branch. This means that all the features developed are pushed to this branch for testing by the team prior to merging the tested features to the *dev-predeploy* branch.


## WearableLearning Android App Development Process

The Android app development process for WearableLearning follows this flow:

*developer-feature-branch* -> *dev-test* branch -> *dev-predeploy* branch -> *master* branch