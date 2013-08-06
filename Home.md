Welcome to the LambdaNative Wiki!

Please bear with us as we complete the LambdaNative 450+ API wiki entries!

| Date | Documentation status |
|:----:|--------|
|2013-08-06 | 

+ API expansion 1/3 complete 
+ Add Application information
 |

|2013-08-02 |  First push of API skeleton |

## Getting started

### Required SDKs

The minimum requirement for developing applications is the
presence of a working gcc compiler. In addition,
cross-compilation requires installation of the appropriate
environments:

#### Android (mac or linux)
1. Install the android SDK and NDK under `/usr/local` and the
API that you want to develop for.  You will need the "SDK
Tools", not the "ADT Bundle".  Once SDK and NDK are
installed, you should have an `android-sdk-*` and
`android-ndk-*` directory.  Make sure to set proper
permissions on the directories to allow your development
account full access.
2. Run `android` to install the APIs (minimum supported API is
8 (Android 2.2) without real-time audio, and API 10 (Android
2.3.3) with real-time audio).
3. Run `android avd` to setup an android virtual device with
your desired API.

#### iOS (mac)
1. Install the iOS SDK. The iOS SDK is part of the Xcode
distribution. For XCode versions newer than 4.5 you also
need to install the matching "Command Line Tools". These
downloads can be found under "Downloads for Apple
Developers" in the iOS Dev Center.
2. Follow the standard online procedures to create an iOS
Development Certificate, and, optionally, an iOS
Distribution Certificate, and register your device(s) for
development.
3. Use XCode to create and sync a Provisioning Profile onto
your device(s). The XCode build chain will not work properly
if you do this step outside of XCode.

#### Linux cross-compilation (mac)
Install a linux cross-compiler under `/usr/local` to create
linux binaries.

#### Windows cross-compiler (mac or linux)
Install a windows cross-compiler under `/usr/local` to
create windows binaries.

#### Windows development environment
If you are developing on a windows machine (not
recommended), install the MSYS development environment.

### Required tools

A number of tools are needed to support the framework.
Please ensure that these are installed on your system:

* `wget` for pulling library code from the net
* `freetype` for rendering vector fonts
* `netpbm` and `ImageMagick` for misc pixmap manipulation
* `ghostscript` for converting vector artwork
* `cmake` for generating XCode projects
* `latex` for generating string textures (actually uses the unicode `xelatex`)
* `tgif` for editing vector artwork (optional)
* `fruitstrap` for installing iOS apps (optional)

### SETUP and PROFILE

Use the provided `SETUP.template` and `PROFILE.template` to
create files `SETUP` and `PROFILE` in the framework
directory matching your setup.

### First build

To start using the framework, type:

    ./configure DemoHelloWorld
    make

this will take a while, as the supporting libraries are
downloaded and compiled for the first time. On completion,
you will have a binary for your local host.

On a suitably configured platform, you can now do:

    ./configure DemoHelloWorld android
    make

    ./configure DemoHelloWorld ios
    make

and binaries for the specified platforms will be built and
packaged.

### Directory structure

    apps/                       applications
    libraries/                  supporting libraries
    modules/                    application modules
    modules/config              application configuration
    modules/eventloop           event handling for GUI applications
    modules/ln_core             general supporting functions
    modules/ln_glcore           low level OpenGL wrapper
    modules/ln_glgui            widget based GUI
    modules/ln_audio            cross-platform audio handling
    bootstraps/                 platform launchers
    tools/pngtools              png texture generator
    tools/ttftools              ttf texture generator

## Please Contribute! 

Documentation is vitally important for the success of 
LambdaNative. Please help contribute corrections and
missing information about API calls. It is 
much appreciated!
