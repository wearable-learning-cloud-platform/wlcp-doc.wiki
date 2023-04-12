# WearableLearning Android Development Environment Setup

Development on the *WearableLearning Android app* (shorthand: *WLApp*) is primarily done through [Android Studio](https://developer.android.com/studio). This wiki page provides information on development environment setup and tools to get you ready to develop code for the WearableLearning Android app. 

## The Android Studio Environment

Android Studio is an integrated development environment (IDE) used for developing applications for the Android mobile operating system. Android Studio provides a user-friendly interface for building Android apps and includes a wide range of features and tools, such as code editing, debugging, testing, and performance analysis. It also comes with a layout editor for designing user interfaces and a built-in emulator for testing apps on different Android devices. As Android Studio is the official IDE for Android app development, we use Android Studio for the development of *WLApp*.

### Step 1: Download and Install Android Studio

Go to [Android Studio](https://developer.android.com/studio) and look for *Android Studio downloads* (about halfway down the page). Select the recommended package for your machine and accept the *Terms and Conditions*. Follow the [Install Android Studio](https://developer.android.com/studio/install) instructions for your specific machine and downloaded package. Once the installation is complete, you will have finished the *Android Studio Setup Wizard*.

### Step 2: Setup Android Studio

Start Android Studio. You may be asked to *Import Android Studio Settings*. Select *Do not import settings* and click OK. When prompted for the *Install Type*, select *Standard* and click Next. There may be other questions related to settings, such as Dark or Light mode, that you can answer based on your own preferences. When you reach the *License Agreements*, accept the agreements and click Finish. Android Studio will begin *Downloading Components*. Once done, select Finish. Once the setup is complete, you will be brought to the *Welcome to Android Studio* screen.

### Step 3: Cloning *WLApp* into Android Studio

From the *Welcome to Android Studio* screen, select *Get from VCS*. You will be brought to the *Get from Version Control* screen. Make sure *Version control* is set to *Git*. If the warning *Git is not installed* is displayed, select *Download and Install*. Once installed, copy and paste the *URL* from [wlcp-android-app](https://github.com/wearable-learning-cloud-platform/wlcp-android-app) (select *Code* and copy the *HTTPS* link). Update the *Directory* to be the location on your local machine that you wish to save this project. Once *URL* and *Directory* and updated, click Clone. If *Trust and Open Project 'wlcp-android-app'?* pops-up, click Trust Project. It may take some time for the project to be cloned and for Gradle, a build automation tool, to download. It's best to let it do its thing before clicking on anything. You can watch the progress of the cloning and downloading at the very bottom of the screen.

### Step 4: Find the Source Code

