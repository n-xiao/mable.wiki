> [!WARNING]
> This guide is for **advanced users**.
> If you wish to install Mable, you should use [this guide](https://github.com/n-xiao/mable/wiki/Installing-Mable).
>

## Objective(s)
Depending on your operating system:
- Generate a Windows `.exe` installer from the Fat-jar (Windows)
- Generate a `.app` app-image from the Fat-jar (MacOS)
- Generate a ¯\\\_(ツ)\_/¯ from the Fat-jar? (Linux)

*i'm so sorry linux ppl, i just dont have enough time rn to troubleshoot java on different distros...\
ya'll figure it out urselves okey?*

## Prerequisites
These should be in your `PATH`:
- [Gradle Build Tool Version 9.2.1 or higher](https://gradle.org/)
- A JDK Distribution with JavaFX (e.g [Azul Zulu FX](https://www.azul.com/downloads/?package=jdk-fx#zulu))
- [WiX Toolset Version 6.0.2](https://github.com/wixtoolset/wix) (**Windows Only** — You can use `winget`)
- A good understanding of your command line on your operating system.

## Step 1: Clone and build
- Clone `https://github.com/n-xiao/mable`.
- Run `gradle wrapper` in the project root directory.
- Run `./gradlew build` in the project root directory.
- Run `./gradlew run` to confirm that there are no runtime errors.

## Step 2: Prepare for packaging
- Create a new empty folder. Let its name be `my-mable` in this guide.
- Navigate to `build/libs` and copy `mable-all.jar` to `my-mable`.
- If you are on Windows, download and place [Mable's app icon (ico)](https://github.com/n-xiao/mable-artifacts/blob/main/media/icons/mable_icon.ico)
in `my-mable`.
- If you are on MacOS, download and place [Mable's app icon (icns)](https://github.com/n-xiao/mable-artifacts/blob/main/media/icons/mable_icon.icns) in `my-mable`.

> [!NOTE]
> The generated Fat-jar (`mable-all.jar`) is **platform-dependent**.
>

## Step 3: Package the Fat-jar
### Execute the following whilst in `my-mable` for:
- **Windows**
```
jpackage
--type exe
--input .
--name Mable
--main-jar mable-all.jar
--main-class code.EntryPoint
--icon mable_icon.ico
--win-shortcut
--win-menu
--win-dir-chooser
```

- **MacOS**
```
jpackage
--type app-image
--input .
--name Mable
--icon mable_icon.icns
--main-jar mable-all.jar
--main-class code.EntryPoint
--mac-package-name "Mable"
--mac-app-category Productivity
```
This may take a few moments to complete.

Once `jpackage` has completed, you should find a `Mable.exe` (if you are on Windows) or `Mable.app` (if you are on MacOS) in `my-mable`.
- `Mable.exe` will run as an installer. Double click it to start the installation wizard.
- `Mable.app` is a runnable application. Double click it to run.