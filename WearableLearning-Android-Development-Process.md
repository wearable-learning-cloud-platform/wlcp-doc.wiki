# WearableLearning Android Development Process

Development on the *WearableLearning Android app* is primarily driven by GitHub branch management. This wiki page provides information on the key git branches used for the WearableLearning Android app development, the development flow and processes followed for app development, and how to manage branches for local development.


## WearableLearning Android App Branches

There are three (3) main branches used for WearableLearning Android app development:

1. `master`

The `master` branch is the *production-live* branch. This means that the code on this branch is the *current version* of the app that is deployed live to users. As such, this branch should also be treated as the top-protected branch for development. All code pushed to this branch should have undergone review and testing through the `dev-test` and `dev-predeploy` branches (this is discussed more below).

2. `dev-predeploy`

The `dev-predeploy` branch is the *production-like* branch. This means that it is the branch closest to production quality as the `master` branch. All *tested and stabilized* development code (from `dev-test`) are pushed to this branch prior to merging to the `master` branch to ensure that the code and new features introduced are stable and will not break the user-facing version in `master`. 

3. `dev-test`

The `dev-test` branch is the *features testing* branch. This means that all the features developed are pushed to this branch for testing by the team prior to merging the *tested and stabilized* features to the `dev-predeploy` branch for final review.


## WearableLearning Android App Development Process

The Android app features development process for WearableLearning follows this workflow:

1. Create a **development branch** from the `master` or `dev-predeploy` branch (this will depend on the current status of the codebase and will typically be discussed with the team)
2. Write and commit code for features you are developing to the **development branch**
3. When the feature code is ready for review, push the **development branch** to the `dev-test` branch for code review and testing
4. When the feature code has been reviewed and stabilized within `dev-test` push the *stable* `dev-test` branch to `dev-predeploy`
5. When the `dev-predeploy` has completed final review and stabilization, push the `dev-predeploy` branch to `master`
6. Remove the **development branch** for cleanup once all pending updates and reviews have been cleared

Each of these steps are discussed in more detail below.

### Step 1: Create a development branch

The first step to developing code for the WearableLearning Android app is to create a new **development branch**. All your code development will be committed to this development branch. Each WearableLearning Android app developer will have their own development branch. 

To create a development branch, create a branch on GitHub from either the `master` or `dev-predeploy` branch (follow this [GitHub Docs for creating new branches](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-and-deleting-branches-within-your-repository#creating-a-branch)). Discuss with the team which would be the best branch to create a new development branch from. Depending on the current status of the codebase, there may be situations when creating a new development branch from `dev-predeploy` would be ideal instead of creating from `master` (e.g., when there are new stable features already in `dev-predeploy`). 

When naming a development branch, the naming format to follow is: `dev-<yourname>-<mmddyyyy_of_branch_creation>`

> Example: [Francisco](https://github.com/franciscastro) is a WearableLearning Android developer and wants to create a new development branch to write code for a new feature. He created a new development branch from the `master` branch on January 10, 2022. His new development branch is thus named `dev-francisco-01102022`.

### Step 2: Write and commit code to the development branch

Once you've created your development branch (e.g., `dev-francisco-01102022`), you can now work on the code in your development branch. Typically, you would be developing your code in Android Studio wherein you can use the Git features of Android Studio to work with the WearableLearning Android app project GitHub repository.

A key component of your development work are the *code commits* that you will be committing to your development branch. Your commits should *always* have a *commit message*. Your code commit messages should be descriptive of the changes you made so that the commits can be referenced later during testing and code review. 

> Example: [Francisco](https://github.com/franciscastro) needed to add a new `TextView` element in the app interface that displays information to the user. After he finishes adding the code to successfully implement this, he commits his changes to his development branch with the commit message: `Added the username TextView element to display the username on screen`.

Additional information on code commits is available in [GitHub Docs](https://docs.github.com/en/pull-requests/committing-changes-to-your-project/creating-and-editing-commits/about-commits).

### Step 3: Push review-ready updates to the `dev-test` branch