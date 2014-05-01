### Bird's eye view

The following is a short outline of how to compile one of the examples (see ```apps/```). If you have some experience in building software then this, and a few minutes, should be enough to build and run one of the examples. If you're stuck with something then continue reading this document.

* Create and edit the files ```SETUP``` and ```PROFILE``` (see the provided *.template files).
* Run ```./configure Calculator``` (without further arguments it should detect and configure the build for your host platform).
* Run ```make```.

The executable will be zipped in a sibling of your ```lambdanative``` directory called ```../lambdanative-cache/packages/```.

### Required SDKs
The minimum requirement for developing applications is the presence of a **working gcc compiler**. 

### Required tools and libraries
A number of tools are needed to support the framework. Please ensure that these are installed on your system:

#### Libraries
* `libfreetype` for rendering vector fonts
* `OpenGL` headers and libraries
* `libasound` for sound if developing on/for Linux
* `libportaudio` from ports if developing on OpenBSD

#### Tools
* `wget` for pulling library code from the net
* `netpbm` and `ImageMagick` for miscellaneous pixmap manipulation
* `ghostscript` for converting vector artwork
* `xelatex` (the unicode version of  `latex`) for generating string textures
* `cmake` for generating XCode projects (only if developing for iOS)
* `tgif` for editing vector artwork (optional)
* `fruitstrap` for installing iOS apps (optional)

### Cross-compilation
Cross-compilation requires installation of the appropriate environments:

#### Android (mac or linux)
1. Install the android SDK and NDK under `/usr/local` and the API that you want to develop for.  You will need the "SDK Tools", not the "ADT Bundle".  Once SDK and NDK are installed, you should have an `android-sdk-*` and `android-ndk-*` directory.  Make sure to set proper
permissions on the directories to allow your development account full access.
2. Run `android` to install the APIs (minimum supported API is 8 (Android 2.2) without real-time audio, and API 10 (Android 2.3.3) with real-time audio).
3. Run `android avd` to setup an android virtual device with your desired API.

#### iOS (mac)
1. Install the iOS SDK. The iOS SDK is part of the Xcode distribution. For XCode versions newer than 4.5 you also need to install the matching "Command Line Tools". These downloads can be found under "Downloads for Apple Developers" in the iOS Dev Center.
2. Follow the standard online procedures to create an iOS Development Certificate, and, optionally, an iOS Distribution Certificate, and register your device(s) for development.
3. Use XCode to create and sync a Provisioning Profile onto your device(s). The XCode build chain will not work properly if you do this step outside of XCode.

#### BlackBerry 10 (mac or linux)
1. Install the BlackBerry Native SDK. 
2. Register as a BlackBerry developer and generate a BlackBerry ID token.
3. Use the SDK Wizard to generate certificates and setup a device for development; generating a debug token and installing it on the device.
4. Update SETUP and PROFILE with the relevant passwords and paths.

#### Linux cross-compilation (mac)
Install a linux cross-compiler under `/usr/local` to create linux binaries.

#### Windows cross-compiler (mac or linux)
Install a windows cross-compiler under `/usr/local` to create windows binaries.

#### OpenWrt cross-compilers (linux)
Install the OpenWrt SDK for your target embedded platform and the system tools
needed by the SDK. Note that only stand-alone (non-gui) applications can be 
built with OpenWrt. The OpenWrt SDK toolchains contain 32bit applications, so
support for 32bit binaries are required on the host.

#### Windows development environment
If you are developing on a windows machine (not recommended), install the MSYS development environment.

### SETUP and PROFILE
Use the provided `SETUP.template` and `PROFILE.template` to create files `SETUP` and `PROFILE` in the framework directory matching your setup.

### First build
To start using the framework, type:

    ./configure DemoHelloWorld
    make

this will take a while, as the supporting libraries are downloaded and compiled for the first time. On completion, you will have a binary for your local host.

On a suitably configured platform, you can now do:

    ./configure DemoHelloWorld android
    make

    ./configure DemoHelloWorld ios
    make

and binaries for the specified platforms will be built and packaged.