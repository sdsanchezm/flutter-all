# Start Flutter on Windows

This guide is for someone who has never used Flutter. It walks through what to install on Windows, how to check that the tools work, how to compile an app, and the habits worth building on day one.

Flutter is Google's toolkit for building apps with one codebase. You write the app in the [Dart](https://dart.dev) language. Flutter draws the user interface itself, so the same UI code can target Windows, Android, iOS, and the web. A screen is a tree of **widgets**: buttons, text, padding, columns, and your own custom pieces.

Use the **stable** channel. As of the official docs (updated November 2026), that line is **Flutter 3.50**. Always download the latest stable bundle from the links below; the version number on the download page is the one to install.

## What you need

| | Minimum to start | Comfortable |
| --- | --- | --- |
| Windows | 64-bit Windows 10 or 11 | Latest Windows 11 |
| Disk | About 10 GB free for Flutter plus one target | 30 GB or more if you add Android Studio and an emulator |
| Memory | 8 GB | 16 GB or more if you run the Android emulator |
| CPU | 64-bit | Virtualization enabled in BIOS (Intel VT-x or AMD-V) if you will use the emulator |

You do **not** need every target on day one. Pick one:

- **Windows desktop** is the fastest way to see your app on this PC.
- **Chrome** is enough to try Flutter for the web.
- **Android** (emulator or a phone) is what you want if the real product is a mobile app.

iOS apps can only be compiled on a Mac with Xcode. You can still write the shared Dart code on Windows.

## Where to download the installers

Install only from these sites.

| Tool | Why you need it | Download |
| --- | --- | --- |
| Git for Windows | Flutter uses Git to download packages and to update the SDK | [https://git-scm.com/download/win](https://git-scm.com/download/win) |
| Flutter SDK (stable) | The `flutter` and `dart` commands | [Install manually](https://docs.flutter.dev/install/manual) or the [SDK archive](https://docs.flutter.dev/release/archive) |
| Visual Studio Code | A light editor. Cursor works the same way because it uses the same extensions | [https://code.visualstudio.com/download](https://code.visualstudio.com/download) |
| Flutter extension | Dart analysis, hot reload, device picker | In the editor: Extensions, search **Flutter** (publisher: Dart Code). It also installs the Dart extension |
| Visual Studio Community | Required to **compile Windows desktop** apps. This is not the same program as Visual Studio Code | [https://visualstudio.microsoft.com/downloads/](https://visualstudio.microsoft.com/downloads/) |
| Google Chrome | Run and debug Flutter web apps | [https://www.google.com/chrome/](https://www.google.com/chrome/) |
| Android Studio | Android SDK, emulator, and a full IDE if you prefer it over VS Code | [https://developer.android.com/studio](https://developer.android.com/studio) |

The manual-install page's Windows bundle is named like `flutter_windows_3.50.0-stable.zip`. If the page shows a newer stable build, use that file.

Optional, from an Administrator PowerShell, if you prefer Microsoft's package manager:

```powershell
winget install --id Git.Git -e
winget install --id Microsoft.VisualStudioCode -e
winget install --id Google.Chrome -e
```

Still use the Flutter docs for the SDK zip, and the Visual Studio installer for the C++ workload. Those two are easy to get wrong from a package manager.

## Install, in this order

### 1. Install Git

1. Download the 64-bit Git for Windows installer.
2. Run it. The defaults are fine.
3. Leave **Git from the command line and also from 3rd-party software** selected. Flutter needs `git` on your PATH.
4. Close the installer, open a **new** PowerShell window, and run:

```powershell
git --version
```

You should see a version number, not "command not found".

### 2. Install the Flutter SDK

Do not put Flutter in `C:\Program Files` or any folder whose path contains spaces or special characters. A path that needs administrator rights will also cause trouble later.

1. Create a folder:

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\develop"
```

2. Download the latest **stable** Windows zip from [Install Flutter manually](https://docs.flutter.dev/install/manual).
3. Extract it. Change the zip name if yours is newer than 3.50.0:

```powershell
Expand-Archive `
  -Path "$env:USERPROFILE\Downloads\flutter_windows_3.50.0-stable.zip" `
  -DestinationPath "$env:USERPROFILE\develop"
```

You should now have:

```text
C:\Users\<you>\develop\flutter\bin\flutter.bat
```

If `flutter.bat` is missing, antivirus quarantined it. Allow that folder, then extract the zip again.

### 3. Add Flutter to your user PATH

1. Press `Windows + Pause` (or `Windows + Fn + B` if there is no Pause key).
2. Open **Advanced system settings** → **Advanced** → **Environment Variables**.
3. Under **User variables**, select **Path** → **Edit**. If Path does not exist, click **New** and name the variable `Path`.
4. Add a new entry:

```text
%USERPROFILE%\develop\flutter\bin
```

5. Move that entry to the top of the list.
6. Click **OK** until every dialog is closed.
7. Close every terminal and editor, then open a new PowerShell and run:

```powershell
flutter --version
dart --version
```

Both commands must print a version. `dart` ships inside the Flutter SDK. Do not install a second Dart SDK unless you have a reason to.

The first `flutter` command downloads more Dart tooling. Let it finish.

### 4. Turn on Developer Mode

Flutter plugins use symbolic links. Windows blocks that unless Developer Mode is on.

1. Run:

```powershell
start ms-settings:developers
```

2. Turn **Developer Mode** on and accept the prompt.

### 5. Install an editor

**Cursor or VS Code (recommended while you learn)**

1. Install [Visual Studio Code](https://code.visualstudio.com/download), or keep using Cursor.
2. Open Extensions (`Ctrl+Shift+X`).
3. Install **Flutter** by Dart Code. Accept the prompt to install **Dart** as well.
4. Open the Command Palette (`Ctrl+Shift+P`) and run **Flutter: New Project** once. If the SDK is not detected, choose the folder `C:\Users\<you>\develop\flutter`.

You can also let VS Code download the SDK for you: Command Palette → **Flutter: New Project** → **Download SDK** → pick `C:\Users\<you>\develop` → **Add SDK to PATH**. Restart the editor and every terminal afterward. The manual zip above is easier to reason about the first time.

**Android Studio (needed for Android, optional as your editor)**

1. Install [Android Studio](https://developer.android.com/studio) and finish the first-run setup wizard. It installs the Android SDK.
2. On the welcome screen, open **More Actions** (or the three-dot menu) → **SDK Manager**.
3. On **SDK Platforms**, install the newest stable platform. Current docs expect **API 36**.
4. On **SDK Tools**, install:
   - Android SDK Build-Tools
   - Android SDK Command-line Tools
   - Android SDK Platform-Tools
   - Android Emulator
   - CMake
   - NDK (Side by side)
5. In Android Studio, install the **Flutter** and **Dart** plugins if you want to edit there: **Settings** → **Plugins**.

Then accept the Android licenses in a new terminal:

```powershell
flutter doctor --android-licenses
```

Type `y` for each prompt.

**Create an emulator**

1. Android Studio → **More Actions** → **Virtual Device Manager**.
2. **Create device** → pick a phone definition (Pixel is fine) → pick a system image with the Play Store → **Finish**.
3. Press the play button next to that device and wait until the phone UI appears.

**A real Android phone**

1. On the phone: **Settings** → **About phone** → tap **Build number** seven times to unlock Developer options.
2. **Settings** → **Developer options** → turn on **USB debugging**.
3. Plug the phone in, accept the RSA prompt on the phone, and install the phone maker's USB driver if Windows does not see the device.

### 6. Install Visual Studio for Windows desktop builds

This step is required for `flutter run -d windows` and `flutter build windows`. Skip it if you only want Chrome or Android for now.

1. Download [Visual Studio Community](https://visualstudio.microsoft.com/downloads/). Community is free.
2. In the installer, select the workload **Desktop development with C++**.
3. Leave the default components for that workload selected, including the Windows SDK and MSVC build tools.
4. Install. This download is large.

Visual Studio Code does not replace this. Flutter's Windows build calls the C++ toolchain from Visual Studio.

### 7. Check the setup

```powershell
flutter doctor -v
```

Read it by platform, not as a single pass/fail score.

- **Flutter** must be a check.
- **Windows Version** must be a check.
- **Visual Studio** must be a check before you compile for Windows.
- **Android toolchain** must be a check before you compile for Android. If it says licenses are unknown, run `flutter doctor --android-licenses` again.
- **Chrome** must be a check before you compile for web.
- A missing Xcode line is normal on Windows.

List devices Flutter can see:

```powershell
flutter devices
```

You want at least one of `windows`, `chrome`, or an Android emulator or phone.

## Create the first app

From a folder where you keep code (this repo is fine):

```powershell
cd C:\ssfs\progs\AA_sdsanchezm\flutter-all
flutter create my_first_app
cd my_first_app
```

`flutter create` writes a small counter app and the platform folders (`windows`, `android`, `web`, and others).

Run it on Windows:

```powershell
flutter run -d windows
```

Or in the editor: open the `my_first_app` folder, select **Windows** in the device dropdown, and press **F5**.

While that session is running:

| Key in the terminal | What it does |
| --- | --- |
| `r` | **Hot reload.** Sends code changes into the running app and keeps state. Use this constantly. |
| `R` | **Hot restart.** Restarts the Dart program and clears state. Use this after changing `main`, globals, or `initState`. |
| `q` | Quit. |

Edit `lib/main.dart`, save, and press `r`. The counter app should update without a full rebuild.

Hot reload does not apply to native files (`android/`, `windows/`, `CMakeLists.txt`) or to a change of dependencies in `pubspec.yaml`. For those, stop the app and run it again.

## How to compile

`flutter run` compiles a **debug** build and stays attached so you can reload. `flutter build` compiles an artifact you can ship or hand to someone else, then exits.

Get packages first whenever `pubspec.yaml` changes:

```powershell
flutter pub get
```

### Debug (daily development)

```powershell
flutter run -d windows
flutter run -d chrome
flutter run -d <deviceId>
```

`flutter devices` prints the `<deviceId>`. If only one device is connected, `flutter run` is enough.

Debug builds are large and slower. They include asserts and the service that powers hot reload. Use them only on your machine.

### Release (what you ship)

```powershell
flutter build windows
flutter build web
flutter build apk
flutter build appbundle
```

| Command | Output you care about | Use it for |
| --- | --- | --- |
| `flutter build windows` | `build\windows\x64\runner\Release\` | A Windows `.exe` and the DLLs beside it. Zip that whole folder. The exe alone will not start. |
| `flutter build web` | `build\web\` | Static files to host on any web server. |
| `flutter build apk` | `build\app\outputs\flutter-apk\app-release.apk` | Sideload onto an Android phone. |
| `flutter build appbundle` | `build\app\outputs\bundle\release\app-release.aab` | Upload to Google Play. Play generates the APKs. |

A release build turns on optimizations and removes the debug service. Test a release build before you share it:

```powershell
flutter run --release -d windows
```

There is a third mode, **profile**, for measuring speed without some debug overhead:

```powershell
flutter run --profile -d windows
```

Do not judge animation smoothness from a debug build.

### Useful compile flags

```powershell
flutter build apk --split-per-abi
flutter build windows --verbose
flutter clean
flutter pub get
```

`--split-per-abi` writes one APK per CPU type (smaller downloads). `flutter clean` deletes `build\` when a compile fails for a stale reason; run `flutter pub get` after it.

### What "compile" is doing

1. The Dart compiler turns `lib/` into native or JavaScript code, depending on the target.
2. The Flutter tool copies the engine, assets, and fonts.
3. For Windows, CMake and Visual Studio compile the C++ runner that hosts the Flutter engine.
4. For Android, Gradle compiles the Android project and packages the APK or app bundle.

Your everyday work stays in `lib/`. You open `android/` or `windows/` when you need permissions, icons, a package name, or a Windows installer setting.

## A map of the project

```text
my_first_app/
  lib/                Dart code. Start here. main.dart runs first.
  test/               Automated tests.
  pubspec.yaml        Name, SDK constraint, dependencies, assets, fonts.
  pubspec.lock        Exact package versions. Commit this for applications.
  analysis_options.yaml   Lint rules.
  android/            Android Gradle project.
  windows/            C++ runner and CMake files.
  web/                index.html and icons for the web build.
  build/              Generated output. Do not edit or commit it.
```

`pubspec.yaml` is the project file. After you add a package or an image, save the file and run `flutter pub get` (the editor usually does this for you).

Declare an image like this:

```yaml
flutter:
  uses-material-design: true
  assets:
    - assets/images/
```

Create `assets/images/` yourself, then use `Image.asset('assets/images/logo.png')`.

## Best practices

### Learn the language before the patterns

Spend an hour on the [Dart language tour](https://dart.dev/language) if you have not written Dart. The pieces that surprise people coming from other languages:

- Types can be omitted, but you should still write them on public APIs.
- Null safety is on. A `String` cannot be `null`. A `String?` can. Use `?.`, `??`, and `!` only when you can explain why.
- `async` / `await` is how you wait for a network call. `Future` is "a value later". `Stream` is "many values over time".

### Keep `build` cheap and honest

`build` describes the UI for the current data. It can run often. Do not start a network request, open a file, or navigate inside `build`.

```dart
class Greeting extends StatelessWidget {
  const Greeting({super.key, required this.name});

  final String name;

  @override
  Widget build(BuildContext context) {
    return Text('Hello, $name');
  }
}
```

- Mark widgets `const` when their fields are const. That lets Flutter skip rebuilding them.
- A `StatelessWidget` has no mutable fields. A `StatefulWidget` keeps mutable data in a separate `State` object. The widget itself is recreated; the `State` lives on.
- Call `setState` only to change data that this widget draws. Do not wrap a huge page in one `setState` if a tiny child changed.

### Split widgets by what they mean

A 400-line `build` method is hard to fix. Extract a widget when a chunk has a name you would say out loud: `OrderSummary`, `PrimaryButton`, `EmptyInbox`.

Prefer many small widgets over deep helper methods that return `Widget`. A widget can be const, tested, and reused. A method cannot.

### Lists, keys, and controllers

- Long lists use `ListView.builder`, not a `Column` of hundreds of children.
- If list items can be reordered, removed, or swapped, give each item a `Key` (`ValueKey(item.id)`).
- Create a `TextEditingController`, `ScrollController`, or `AnimationController` in `initState`, and `dispose` it in `dispose`.

### After an `await`, the widget may be gone

```dart
Future<void> _load() async {
  final data = await api.fetchOrders();
  if (!mounted) return;
  setState(() => _orders = data);
}
```

`mounted` is false if the user already left the screen. Using `context` after that can throw.

### Pick a state style that matches the app

| Situation | Use |
| --- | --- |
| A checkbox or text field that only this screen cares about | `StatefulWidget` and `setState` |
| A value a few widgets below need | Pass it through the constructor, or `InheritedWidget` |
| App-wide data: signed-in user, cart, theme | A `ChangeNotifier` (or the [provider](https://pub.dev/packages/provider) package), or [Riverpod](https://pub.dev/packages/flutter_riverpod) once the app has several features |

Start with `setState`. Move shared state out when a second screen needs the same data. Adopting a large architecture on a one-screen demo hides the thing you are trying to learn.

Business rules (price calculation, validation, mapping API JSON) belong in plain Dart classes, not in widgets. Widgets call those classes and draw the result.

### Dependencies

- Add packages with `flutter pub add <name>` so the version constraint is written for you.
- Read the package page on [pub.dev](https://pub.dev) and check that it supports your Flutter SDK.
- Prefer official or well-maintained packages: `http` or `dio` for HTTP, `go_router` for navigation once you have more than a couple of screens, `shared_preferences` for small settings.
- Run `flutter pub outdated` occasionally. Upgrade on purpose, then run the app and the tests.
- Commit `pubspec.lock` for an app so every machine gets the same versions. Library packages are the exception; do not commit a lockfile there.

### Lints, format, and tests

The generated `analysis_options.yaml` already includes `package:flutter_lints`. Keep it, and treat analyzer warnings as work to finish, not as noise.

```powershell
dart format .
flutter analyze
flutter test
```

Format before you commit. `flutter analyze` catches dead code, unused imports, and many API mistakes. `flutter test` runs `test/`. Add a widget test when a screen has a rule you are afraid to break ("the Save button stays disabled until the form is valid").

### UI

- Use `Theme.of(context)` for colors and text styles. Hard-coded colors drift apart across screens.
- New projects already use Material 3. Stay on it.
- Support a narrow window. A `Row` of many children overflows on a phone. Use `Expanded`, `Flexible`, or a `Wrap`, and scroll when the content is taller than the screen.
- Every interactive control needs a label a screen reader can read. Icons that are buttons need a `tooltip` or a `Semantics` label.
- Loading, empty, and error are three real screens. Show them. A spinner with no failure path feels broken the first time the network drops.

### Platform and release hygiene

- Set a real application id before you publish. Android: `applicationId` in `android/app/build.gradle` (or `build.gradle.kts`). Windows: the company and product name in `windows/runner/Runner.rc`.
- Never commit API secrets, keystores, or `google-services.json` from a production project if the repo is public. Signing passwords stay outside git.
- The Android release build needs a keystore. Debug builds use a debug key automatically, so `flutter run` works before you create one.
- Ship the whole Windows `Release` folder, or an installer you build around it. Do not email only the `.exe`.
- Run `flutter doctor -v` after you update Flutter (`flutter upgrade` on stable).

### What to ignore at the beginning

Generated folders (`build/`, `.dart_tool/`) and the bulk of the platform runners. Also ignore channel hopping. Stay on stable until a bug fix you need exists only on beta.

## A normal day of work

```powershell
cd C:\ssfs\progs\AA_sdsanchezm\flutter-all\my_first_app
flutter pub get
flutter run -d windows
```

1. Change `lib/`.
2. Save and hot reload.
3. When the behavior is right, run `dart format .`, `flutter analyze`, and `flutter test`.
4. When you are ready to hand someone a build, run `flutter build windows` or the target you actually ship.

## Problems you will probably hit

| What you see | What to do |
| --- | --- |
| `flutter` is not recognized | PATH was edited in a terminal that was already open. Close every terminal and the editor, then try again. Confirm `%USERPROFILE%\develop\flutter\bin` is in the **user** Path. |
| `Building with plugins requires symlink support` | Turn on Developer Mode (`start ms-settings:developers`). |
| `flutter.bat` missing after unzip | Antivirus ate it. Exclude the Flutter folder and unzip again. |
| Visual Studio is installed but doctor still complains | The C++ workload is missing. Open **Visual Studio Installer** → **Modify** → **Desktop development with C++**. |
| Android licenses | `flutter doctor --android-licenses` |
| Emulator will not start | Enable virtualization in BIOS. In Windows, turn **Windows Hypervisor Platform** on, reboot, and try again. A physical phone is a valid way forward. |
| `Unable to generate build files` on Windows after switching Visual Studio versions | Delete `build\` (or run `flutter clean`) and build again so CMake picks the new generator. |
| Hot reload did nothing | The change was in `initState`, a global, or a native file. Press `R` or stop and `flutter run` again. |
| Gradle or Android build fails after an SDK update | `flutter clean`, then `flutter pub get`, then run again. Read the first error, not the last fifty lines. |

Official troubleshooting: [https://docs.flutter.dev/install/troubleshoot](https://docs.flutter.dev/install/troubleshoot)

## What to learn next

1. [Dart language tour](https://dart.dev/language) if the syntax still feels new.
2. [Flutter learning pathway](https://docs.flutter.dev/get-started/codelab): three small apps, then state, HTTP, and navigation.
3. [Widget catalog](https://docs.flutter.dev/ui/widgets) when you need a control and do not know its name.
4. [Layout](https://docs.flutter.dev/ui/layout) (`Row`, `Column`, `Stack`, constraints). Most early bugs are layout bugs.
5. [Cookbook](https://docs.flutter.dev/cookbook) for short recipes: forms, lists, networking, images.

When `flutter doctor` is clean for the one platform you chose, and `flutter run` shows the counter app, the install is done. Everything after that is Dart in `lib/`.
