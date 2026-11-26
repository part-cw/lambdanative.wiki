# [(system-shareddirectory)](../blob/master/modules/config/config.scm)

Returns a path string and is **not** created automatically at startup. Call `(create-directory (system-shareddirectory))` before writing files so apps that do not use shared storage leave the user's filesystem untouched.

### Platform Locations

| Platform | Resolved Path | Notes |
| :--- | :--- | :--- |
| **Android** | `/storage/emulated/0/Documents/<SYS_APPNAME>` | Uses `Environment.DIRECTORY_DOCUMENTS`. Accessible to companion apps and file managers under Scoped Storage without exposing private files in `(system-directory)`. |
| **iOS** | `<AppGroupContainer>/<SYS_APPNAME>` (if `SYS_IOSAPPGROUP` is set) or `NSDocumentDirectory` | Falls back to `(system-directory)` (`NSDocumentDirectory`), which is visible in Finder/iTunes in `normal`/`debug` builds and hidden in `release` builds (`UIFileSharingEnabled=false`). |
| **Desktop (macOS / Linux / Windows / BSD)** | Same as `(system-directory)` | Defaults to the application's standard working/data directory. |

### Configuring iOS App Groups (Optional)
To share `(system-shareddirectory)` between multiple iOS apps signed by the same Apple Developer team (even in `release` builds):

1. Register an **App Group** (e.g., `group.org.lambdanative.shared`) in the Apple Developer Portal and enable it on the App IDs and provisioning profiles for each participating app.
2. Set `SYS_IOSAPPGROUP` in your `PROFILE` or the app's `APP` file:
   ```sh
   SYS_IOSAPPGROUP="group.org.lambdanative.shared"
