## iOS
In the below, replace `<app>` with the name of your application (either the name of the directory in which your app resides, or the value of `CFBundleExecutable` in `Info.plist` if you have edited it manually). Additionally, `<locase_app>` refers to `<app>` with all letters in lowercase.

1. At [Apple Developer](https://developer.apple.com/account/ios/identifier/bundle), under the sidebar in Identifiers > App IDs, create a bundle ID for your app. This must be the same as the value of `CFBundleIdentifier` in your `Info.plist` file. For LambdaNative apps, this will be `SYS_ORGTLD.SYS_ORGSLD.<locase_app>`, where `SYS_ORGTLD` and `SYS_ORG_SLD` are as declared in the `PROFILE` file.
1. At [iTunes Connect](https://itunesconnect.apple.com/), create a new app with name `<app>`. For bundle ID, select from the dropdown the ID that was just created in the previous step.
1. Build the app in release mode using `./configure <app> ios release` followed by `make`.
1. After the app has been successfully built, it will output the location of your `.ipa` file (e.g. `~/Library/Caches/lambdanative/packages/<app>.ipa`). 
1. In the Xcode menu, select `Xcode > Open Developer Tool > Application Loader`, login to your iTunes Connect account, and choose the `.ipa` file that was just created.
1. Continue with the process normally on iTunes Connect.