* Install Oracle JDK (http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

* Install Android SDK  (https://dl.google.com/android/installer_r24.4.1-windows.exe)

* Run SDK Manager and install updates + Extras/Intel x86 Emulator Accelerator (HAXM installer)

* Add system variable **GRADLE_OPTS** with value `-Xmx1024m`

* Add system variable **ANDROID_HOME** with value `C:\Program Files (x86)\Android\android-sdk`

* Add system variable **ANDROID_NDK_PATH** with value `C:\Program Files\Android\ndk\android-ndk-r11c`

* Add `%ANDROID_HOME%\tools;%ANDROID_HOME%\platform-tools;`  to the PATH