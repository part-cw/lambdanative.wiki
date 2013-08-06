The `CONFIG_IOS.in` file contains the iOS plist configuration used
when building an iOS version of the application. @Parameters@ are
are expanded per `autoconf` convention. Comments are prefixed
with `#`. The `#+` prefix is used to inject defines into the 
iOS bootstrap code. For example,

```
#+ #define USE_NOLOCK
```
will prevent the screen from locking while the application is
running on an iOS device.

```
$ cat apps/uSquish/CONFIG_IOS.in 
# iphone options for plist and bootstrap)
# To activate, uncomment (plist) or add + after hash (bootstrap)
########################
#
# bootstrap options
#
# don't allow the screen to lock
#+ #define USE_NOLOCK
#
# load last image on startup
# #define USE_CAMERAROLL
#
# execute audioinit at startup
# #define USE_AUDIOINIT
# beef volume to max at startup (sensor related)
# #define USE_AUDIOVOLUMEINIT
#
# generate device orientation events
# #define USE_ORIENTATION
#
# #define USE_MULTITOUCH
#
# #define USE_GYROSCOPE
#
#########################
#
# plist
#
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
<key>CFBundleDevelopmentRegion</key>
<string>English</string>
<key>CFBundleExecutable</key>
<string>@SYS_APPNAME@</string>
<key>CFBundleIdentifier</key>
<string>@SYS_ORGTLD@.@SYS_ORGSLD@.@SYS_LOCASEAPPNAME@</string>
<key>CFBundleInfoDictionaryVersion</key>
<string>6.0</string>
<key>CFBundleLongVersionString</key>
<string>@SYS_APPVERSION@</string>
<key>CFBundlePackageType</key>
<string>APPL</string>
<key>CFBundleResourceSpecification</key>
<string>ResourceRules.plist</string>
<key>CFBundleSignature</key>
<string>????</string>
<key>CFBundleSupportedPlatforms</key>
<array>
<string>iPhoneOS</string>
</array>
<key>CFBundleVersion</key>
<string>@SYS_APPVERSION@</string>
<key>CFBundleDisplayName</key>
<string>@SYS_APPNAME@</string>
<key>CSResourcesFileMapped</key>
<true/>
<key>LSRequiresCarbon</key>
<true/>
<key>NSHumanReadableCopyright</key>
<string></string>
<key>CFBundleIconFiles</key>
<array>
<string>Icon.png</string>
<string>Icon@2x.png</string>
<string>Icon-72.png</string>
<string>Icon-72@2x.png</string>
</array>
### hide top status bar
<key>UIStatusBarHidden</key>
<true/>
### prevent auto-shading of icon
#<key>UIPrerenderedIcon</key>
#<true/>
### allow files to be accessed from iTunes
#<key>UIFileSharingEnabled</key>
#<true/>
### allow wifi when asleep
#<key>UIRequiresPersistentWiFi</key>
#<true/>
### allow wifi/audio when in background 
#<key>UIBackgroundModes</key>
#<array>
##<string>voip</string>
#<string>audio</string>
#</array>
### require specific hardware
#<key>UIRequiredDeviceCapabilities</key> 
#<array> 
#<string>microphone</string> 
##<string>still-camera</string> 
#</array>
### yes, exit on exit, really 
#<key>UIApplicationExitsOnSuspend</key> 
#<true/>
</dict>
</plist>
#eof
```