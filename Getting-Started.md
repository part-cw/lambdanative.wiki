### How to build an example

The following is a short outline of how to compile one of the examples (see ```apps/```). If you have some experience in building software then this, and a few minutes, should be enough to build and run one of the examples. If you get stuck with something then continue reading this document.

Step 1: Clone the LambdaNative repository: 
```
git clone https://github.com/part-cw/lambdanative.git 
```
Step 2: Create (and edit as needed) the files ```SETUP``` and ```PROFILE``` (see the provided *.template files):
```
cd lambdanative
cp SETUP.template SETUP
cp PROFILE.template PROFILE
```
Step 3: Configure an example app:
```
./configure Calculator
==> configured to build Calculator for macosx in normal mode
 == using source in /somewhere/lambdanative/apps/Calculator
```
Step 4: Start the build:
```
make
```

The first build will take a while, as the supporting libraries are downloaded and compiled for the first time. The build may also stop once a while and complain about missing dependencies. If so, just install what is missing and resume. The final executable will be generated in the LambdaNative cache directory, and can be installed to the desktop and launched with ```make install```.

On a suitably configured platform, you can now do:

    ./configure DemoHelloWorld android
    make

    ./configure DemoHelloWorld ios
    make

and binaries for the specified platforms should be built and packaged. On the Mac, the packages will be placed in ``` ~/Library/Caches/lambdanative/packages/``` and on linux in ``` ~/.cache/lambdanative/packages/```.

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
* `automake`(aclocal) and `autoconf` for generating build files
* `netpbm` and `ImageMagick` for miscellaneous pixmap manipulation
* `ghostscript` and `ps2eps` for converting vector artwork
* `xelatex` (the unicode version of  `latex`) for generating string textures (optional, but _recommended_)
* `bc` and `python` (if developing for android)
* `cmake` for generating XCode projects (only if developing for iOS)
* `tgif` for editing vector artwork (optional)
* `fruitstrap` for installing iOS apps (optional)

For example, on a clean Ubuntu install, the following command will install all necessary packages: 
```bash 
sudo apt install git autoconf build-essential libtool libgl1-mesa-dev libfreetype6-dev libasound2-dev netpbm imagemagick ghostscript ps2eps texlive-xetex  libxext-dev 
```

##### Note on using OSX to host builds
If using MacPorts, xelatex is available under the package texlive-xetex, and LambdaNative requires the tipa tex package, available from MacPorts under the package texlive-fonts-recommended.

### Cross-compilation
Cross-compilation requires installation of the appropriate environments:

#### Android (macOS or Linux)
LambdaNative uses Android Gradle Plugin 9.5.0 and Gradle 9.9.2 through the Gradle Wrapper. JDK 17 or newer, Android SDK Platform 35, and the Android NDK configured by LambdaNative are required. A separate system Gradle installation is not required.

Install or configure the Android SDK and NDK:
* Set `ANDROIDSDK` and `ANDROIDNDK` in `SETUP`.
* SDK/NDK locations are also detected automatically in common locations.
* The SDK location can be anywhere; paths containing `android-sdk-macosx` are examples only.

Modern Android command-line-tools archives use:
`<android-sdk>/cmdline-tools/latest/bin/sdkmanager`

If the archive extracts as `cmdline-tools/cmdline-tools`, rename it: `mv <android-sdk>/cmdline-tools/cmdline-tools <android-sdk>/cmdline-tools/latest`

Older archives may use: `<android-sdk>/cmdline-tools/tools/bin/sdkmanager`

Install the required SDK components, replacing the NDK version with the version shown by `sdkmanager --list`:
`<android-sdk>/cmdline-tools/latest/bin/sdkmanager "platform-tools" "platforms;android-35" "ndk;<installed-ndk-version>"`

Alternatively, configure an existing SDK and NDK in `SETUP`:
```
ANDROIDSDK=/absolute/path/to/android-sdk`
ANDROIDNDK=/absolute/path/to/android-ndk`
ANDROIDAPI=35
```

The first build requires network access to download Gradle and its Android dependencies. The configured Android API remains the native toolchain API and the app's minimum SDK, while the target SDK is Android 35.

Build an app with:
```
./configure <app-name> android
make
```

#### iOS (macOS)
1. Install Xcode 9 or higher and the corresponding command line tools, found under [More Downloads for Apple Developers](https://developer.apple.com/download/more/).
2. Follow the standard online procedures to create an iOS Development Certificate, and, optionally, an iOS Distribution Certificate, and register your device(s) for development.
3. Use Xcode to create and sync a Provisioning Profile onto your device(s). The Xcode build chain will not work properly if you do this step outside of Xcode.
4. Load the Keychain Access app on your Mac, search for "iPhone", then copy the full text of the title of `iPhone Developer: XXX` and `iPhone Distribution: YYY` into the `PROFILE` file in the appropriate spots.
5. In the `SETUP` file, set `IOSVERSION` to 6.0 or higher. (**Xcode 10 requires IOSVERSION >7**)

#### BlackBerry 10 (macOS or Linux)
1. Install the BlackBerry Native SDK. 
2. Register as a BlackBerry developer and generate a BlackBerry ID token.
3. Use the SDK Wizard to generate certificates and setup a device for development; generating a debug token and installing it on the device.
4. Update SETUP and PROFILE with the relevant passwords and paths.

#### Linux cross-compilation (macOS)
Install a linux cross-compiler under `/usr/local` to create linux binaries.

#### Windows cross-compiler (macOS or Linux)
Install a windows cross-compiler under `/usr/local` to create windows binaries.<br> 
For **Ubuntu**, install mingw: `$ sudo apt-get install mingw-w64`<br>
For **macOS** [CrossGCC](https://web.archive.org/web/20180625180913/http://crossgcc.rts-software.org/doku.php?id=start) works quite well. On newer versions using homebrew `brew install mingw-w64` and 'WIN32SDK=/usr/local/Cellar/mingw-w64/7.0.0_2/toolchain-i686' in _SETUP_ also works.

#### OpenWrt cross-compilers (Linux)
Install the OpenWrt SDK for your target embedded platform and the system tools
needed by the SDK. Note that only stand-alone (non-gui) applications can be 
built with OpenWrt. The OpenWrt SDK toolchains contain 32bit applications, so
support for 32bit binaries are required on the host.

#### Windows development environment
If you are developing on a windows machine (not recommended) you have two options:
MinGW and the MSYS development environment, or the Cygwin development environment.

Cygwin caution: Please note that the `PATH` environment can cause weird behaviour
of the Cygwin system. This is especially true if a MinGW installation is present on
the system. The best option to ensure that the environment is sane, is
to limit `PATH` to cygwin directories only by editing `/etc/profile`.