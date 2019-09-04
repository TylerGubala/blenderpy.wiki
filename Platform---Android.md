# Android as a portable creation studio

Despite being a ubiquitous and mature platform, Android has very little in the way of content creation despite being powerful and capable. Several years ago someone made a demo port of Blender on Android; it could be possible then to make a Blender-as-a-Python-module that is compatible with Android. This could support some interesting applications such as Blender in a Termux job.

An APK (Android application package) can be downloaded from here:

https://download.blender.org/demo/android/

https://mirrors.dotsrc.org/blender/blender-demo/android/ (mirror)

You will want to take the ["Blender_8_19_12.apk"](https://download.blender.org/demo/android/Blender_08_19_12.apk) one.

Then, you will be able to open any Blender file using ESFileExplorer (working on Samsung Galaxy S5 Android 6.0.1)

Attempting to install the APK onto a recent Android (9) AVD emulator seems fruitless however since it rejects the APK and does not provide error logging:

![system install error v9](images/platform_android/avd_apk_install_failure.PNG)

Above: the error we recieve when installing the `.apk` from within the system.

![Drag and drop error v9](images/platform_android/avd_apk_error_string_error.PNG)

Above: the error we recieve when performing a "drag and drop" `.apk` install.

We can try to install it onto a Android 6 system image, but you will encounter a similar error:

![our system image of choice](images/platform_android/avd_new_emulator_v6.PNG)

![drag and drop v6](images/platform_android/avd_apk_error_onv6_no_matching_abis.PNG)

Above: the error we recieve when performing a "drag and drop" `.apk` install.

Despite being somewhat disappointing, this at least signals us to what the problem is.

## Possible causes

This could however just be because of the android system image being compiled for arm-abi, while the emulator is running in `x86`. To test, we download a `Android 6.0 Marshmallow armeabi-v7a` System image, using the "Other System Images" button when setting up a new virtual device.

![The correct system image!](images/platform_android/avd_android_v6armeabi-v7a_image.PNG)

Once the system image is created, wait for it to boot up (can take over 20 minutes _do not be surprised_) and then drag and drop the `.apk` on your host computer from the Downloads folder into the Android Emulator window.

Be prepared to wait, as using an emulator to emulate the processes and functions of hardware that does not match your own can be quite tedious.

_Some time later..._

![It is installed!](images/platform_android/avd_blender_installed_on_android6_armeabi-7.PNG)

![Blender opens, albeit slowly](images/platform_android/avd_running_blender_demo.PNG)

As can be seen, Blender was installed, but it had to be on the correct implementation, since the native binaries providing underlying implementations only functioned on the `armeabi-v7a` version of the emulator.

So, despite there being some work to be done I think Blender and `bpy` on Android is quite possible.

## Alternative Solution

It may also be possible to push the libraries to /system/lib through the emulator per [this stackoverflow answer](https://android.stackexchange.com/a/179485) but I have not tested that yet.

![the necessary libs](images/platform_android/necessary_libs.PNG)