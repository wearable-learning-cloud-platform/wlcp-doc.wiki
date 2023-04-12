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

You should [Get to know the Android Studio UI](https://developer.android.com/studio/intro/user-interface) before continuing. To find the source code, make sure *Project* is selected in the *Tool window bar* and *Android* is selected at the top of the *Tool window*. Expand *app* > *java* > *com.example.wearablelearning*. All Kotlin files are in this folder. Expand *res*. All resource files are in the subfolders of *res*.

### Step 5: Run *WLApp* in an Emulator

In the *Toolbar*, you should see *No Devices*. Select *Device Manager*. In the *Device Manager*, you have two device options: *Virtual* and *Physical*. To use an emulated device, select *Virtual* and click *Create device*. The *Select Hardware* screen will pop-up. Select a device (Pixels are a safe choice) and click Next. Select a system image (*i.e.,* API release). You will have to download the system image before using it (click the download icon to the right of the *Release Name*. Finish the virtual device configuration.

In the *Device Manager*, you should see the virtual device you just created. Select the *Launch this AVD in the emulator* button (the triangle under *Actions*). The emulator will take a few moments to load, but once loaded you should see *WLApp* load in the emulator.

## Additional Resources
If you are new to Android Studio or haven't used it in a while, check out the resources below:
* [Meet Android Studio](https://developer.android.com/studio/intro)
* [Get to know the Android Studio UI](https://developer.android.com/studio/intro/user-interface)
* [Android Basics in Kotlin](https://developer.android.com/courses/android-basics-kotlin/course?gclid=CjwKCAjwrdmhBhBBEiwA4Hx5g8HyK6CM2YXz4Cu9tKYeu33VIx_d4FLph8q2lkxYRSXqoNzJZp-KnBoCciwQAvD_BwE&gclsrc=aw.ds)
* [How to Use Git in Android Studio](https://betterprogramming.pub/how-to-use-git-in-android-studio-part-1-a8a554006aad) (important: you should follow the [WearableLearning Android Development Process](https://github.com/wearable-learning-cloud-platform/wlcp-doc/wiki/WearableLearning-Android-Development-Process#wearablelearning-android-development-process).