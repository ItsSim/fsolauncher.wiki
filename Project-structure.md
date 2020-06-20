Detailed description of each folder and file, as of version 1.7.6. Each folder should have a README.md that also contains descriptions.
> Upcoming version 1.8.0 will feature a complete rewrite of the code. <br /><br />This will be the first major rewrite of the application since its launch in 2016. Launcher features will remain identical, so users should not be able to notice any change. The Electron source will still follow the same philosophy and architecture as < 1.8.0, but the code quality and readability will be thoroughly improved.<br /><br />
This change will be the last major update to the launcher and afterwards focus will be shifted towards version 2.0.0 which is a complete launcher redesign to get with the times and achieve a new modern (but still simmy!) look, of which a part of has already debuted on https://beta.freeso.org.

## release
Folder where Electron binaries are generated and where the final build is prepared.
* **asar** — Contains asar packages generated from running `npm run buildasar`. Used mainly for Windows builds to quickly prepare new builds by replacing app.asar and app.asar.unpacked in `fsolauncher-win32-ia32/resources`.
* **fsolauncher-build-extras** — Files that need to be copied to the final build folder on Windows (`fsolauncher-win32-ia32`).
* **fsolauncher-mac-extras** — MacExtras that are exposed on https://beta.freeso.org/LauncherResourceCentral. They are a copy of the official FreeSO ones, but with a change in freeso.command to allow the launcher to pass its own parameters.
* **fsolauncher-win32-ia32** — Windows build folder.
* **FreeSO Launcher-darwin-x64** — Darwin (macOS) build folder.
* win32-ia32.iss — Windows Installer InnoSetup script. Generates a Windows installer for `fsolauncher-win32-ia32`.
## src
Actual launcher source code.
* **FSOLauncher** — Contains launcher code that runs in the main process.
  * **FSOLauncher/Library** — Reusable classes to help implement launcher features.
    * **FSOLauncher/Library/Installers** — Installer classes with full routines to install software: download - extraction - cleanup.
      * CompleteInstaller.js — Installer that is run when clicking the `Complete Installation` button, installs everything required to play FreeSO on Windows or macOS.
      * ExecutableInstaller.js — Runs external installers that are located in the /bin/ folder.
      * FilePlanetInstaller.js — Installs The Sims Online from archive.org FilePlanet files.
      * GitHubInstaller.js — Installs FreeSO from GitHub. Uses ServoInstaller.js as an alternative download if it fails.
      * MacExtrasInstaller.js — Installs the MacExtras for macOS users. 
      * MonoInstaller.js — Installs the Mono Framework for macOS users.
      * RemeshesInstaller.js — Installs the remesh package zip.
      * SDLInstaller.js — Installs SDL2 for macOS users.
      * ServoInstaller.js — Alternative install for FreeSO. Not necessarily from Servo.
      * SimitoneInstaller.js — Installs the latest Simitone release from GitHub.
    * IPCBridge.js — Bridge for IPC communication from the main to the renderer process. For example, to invoke a `Modal` or take the user to another screen.
    * Modal.js — Static class that contains all the Modals the launcher can show.
    * Registry.js — Class that is used to check if a program is installed. On Windows it’s done via the registry. On macOS, the actual existence of the software on disk is checked.
    * RendererEvent.js — Wrapper class for events bound in FSOLauncher/EventHandlers.js
    * Toast.js — Toasts that can be invoked by the main process. Created for simplicity because toasts are used a lot.
    * cabinet.js — Class that extracts cabinet files.
    * download.js — Generic download class that handles archive.org’s shortcomings.
    * unzip.js — Generic class to unzip files, using `yauzl`.
  * EventHandlers.js — Event bindings from the renderer to the main process. 
  * FSODetector.js — Script that detects FreeSO running on Windows, used to allow the user to change the installation path easily if they run FreeSO.exe.
  * FSOLauncher.js — Main FreeSO class file, where most of the functionality is implemented with help from the classes in FSOLauncher/Library.
* **FSOLauncher_UI** — Contains launcher code that runs in the renderer process.
  * **FSOLauncher_UI/FSOLauncher_Fonts** — Fonts used across the launcher.
  * **FSOLauncher_UI/FSOLauncher_Images** — Images used across the launcher.
  * **FSOLauncher_UI/FSOLauncher_Sounds** — Sounds used across the launcher.
  * **FSOLauncher_UI/FSOLauncher_Styles** — CSS styles used across the launcher. Divided by themes.
  * **FSOLauncher_UI/vendor** — External client-side dependencies, socket.io and howler.js
  * FSOLauncher.css — Main CSS file.
  * FSOLauncher.pug — Launcher markup. [Uses pug syntax](https://pugjs.org/api/getting-started.html). 
  * UIText.json — Launcher UI string translations.
  * client.js — Client-side JavaScript that runs on page load.  
* **export/LanguagePacks** — Contains game translations for UI strings. These are copied over to the user’s installation folder when they change the language in settings.
  * **export/LanguagePacks/{Language}**
    * **export/LanguagePacks/{Language}/FSO** — File structure that will be copied to the FreeSO installation folder.
    * **export/LanguagePacks/{Language}/TSO** — File structure that will be copied to the TSO installation folder.
* .eslintrc.js — ESLint configuration file.
* beta.icns — FreeSO icon for macOS.
* beta.ico — FreeSO icon for Windows.
* beta.png — PNG FreeSO icon for when .icns and .ico are not appropriate.
* darwin-app-menu.js — App menu for the launcher (only on macOS).
* main.js — Launcher entry point.
* osx_dmg.png — Background image for macOS DMG.
* package.json — NPM package.json
## tools
Tools for preparing Electron builds and the installer. Currently only tools for Windows.
* LauncherIconGroup.ico — FreeSO icon to use with Resource Hacker.
* apply.bat — Applies the `launcher.manifest` file to the fsolauncher.exe present in the folder (you need to copy it from /release/fsolauncher-win32-ia32).
* innosetup-x.x.x.exe — InnoSetup... setup for Windows.
* mt.exe — Manifest tool for Windows.
* resource_hacker.zip — Resource Hacker to modify fsolauncher.exe’s icon and information. You must do this before applying the manifest with `apply.bat`.