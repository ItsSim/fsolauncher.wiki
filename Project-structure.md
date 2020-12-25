Detailed description of each folder and file, as of version `1.7.6`. Each folder should have a README.md that also contains descriptions.
> Upcoming version 1.8.0 will feature a complete rewrite of the code and will refresh the launcher’s design. <br /><br />This will be the first major rewrite of the application since its launch in 2016. Launcher features will remain identical, so users should not be able to notice any major changes except for a design refresh and some extra features. The Electron source will still follow the same philosophy and architecture as < 1.8.0, but the code quality and readability will be thoroughly improved.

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
* **fsolauncher** — Contains launcher code that runs in the main process.
  * **fsolauncher/library** — Reusable classes to help implement launcher features.
    * **fsolauncher/library/installers** — Installer classes with full routines to install software: download - extraction - cleanup.
      * complete-installer.js — Installer that is run when clicking the `Complete Installation` button, installs everything required to play FreeSO on Windows or macOS.
      * executable-installer.js — Runs external installers that are located in the `/bin/` folder.
      * fileplanet-Installer.js — Installs The Sims Online from archive.org FilePlanet files.
      * github-installer.js — Installs FreeSO from GitHub. Uses ServoInstaller.js as an alternative download if it fails.
      * macextras-installer.js — Installs the MacExtras for macOS users. 
      * mono-installer.js — Installs the Mono Framework for macOS users.
      * remeshes-installer.js — Installs the remesh package zip.
      * sdl-installer.js — Installs SDL2 for macOS users.
      * servo-installer.js — Alternative install for FreeSO. Not necessarily from Servo.
      * simitone-installer.js — Installs the latest Simitone release from GitHub.
    * ipc-bridge.js — Bridge for IPC communication from the main to the renderer process. For example, to invoke a `Modal` or take the user to another screen.
    * modal.js — Static class that contains all the Modals the launcher can show.
    * registry.js — Class that is used to check if a program is installed. On Windows it’s done via the registry. On macOS, the actual existence of the software on disk is checked.
    * renderer-event.js — Wrapper class for events bound in `fsolauncher/event-handlers.js`
    * toast.js — Toasts that can be invoked by the main process. Created for simplicity because toasts are used a lot.
    * cabinet.js — Class that extracts cabinet files.
    * download.js — Generic download class that handles archive.org’s shortcomings.
    * unzip.js — Generic class to unzip files, using `yauzl`.
  * event-handlers.js — Event bindings from the renderer to the main process. 
  * fsodetector.js — Script that detects FreeSO running on Windows, used to allow the user to change the installation path easily if they run FreeSO.exe.
  * fsolauncher.js — Main FreeSO class file, where most of the functionality is implemented with help from the classes in FSOLauncher/Library.
* **fsolauncher_ui** — Contains launcher code that runs in the renderer process.
  * **fsolauncher_ui/fsolauncher_fonts** — Fonts used across the launcher.
  * **fsolauncher_ui/fsolauncher_images** — Images used across the launcher.
  * **fsolauncher_ui/fsolauncher_sounds** — Sounds used across the launcher.
  * **fsolauncher_ui/fsolauncher_styles** — CSS styles used across the launcher. Divided by themes.
  * **fsolauncher_ui/vendor** — External client-side dependencies, socket.io and howler.js
  * fsolauncher.css — Main CSS file.
  * fsolauncher.pug — Launcher markup. [Uses pug syntax](https://pugjs.org/api/getting-started.html). 
  * uitext.json — Launcher UI string translations.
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