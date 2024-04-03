# Microsoft Windows
## "Windows protected your PC"
On Windows, when trying to open the launcher for the first time, this window might appear:
<div align="center">
<img src="https://user-images.githubusercontent.com/35347872/234026326-a13d9549-4799-472c-8d86-6ec44dac31ee.png" data-canonical-src="https://user-images.githubusercontent.com/35347872/234026326-a13d9549-4799-472c-8d86-6ec44dac31ee.png" width="300" />
</div>

This is because the launcher is not signed. Signing applications costs developers hundreds of dollars and &ndash; for an open-source project &ndash; it is not viable. However, rest assured that the launcher is safe to run, and the source code is publicly available in this repository to be reviewed if necessary.

To be able to open the launcher, you need to click "More info" and then "Run anyway"
<div align="center">
<img src="https://user-images.githubusercontent.com/35347872/234026408-3aaedef7-c327-4711-8d22-bc628cae5fd4.png" data-canonical-src="https://user-images.githubusercontent.com/35347872/234026408-3aaedef7-c327-4711-8d22-bc628cae5fd4.png" width="300" />
</div>

## I can't run the game because the launcher does not detect the components as installed<br/>No green check marks in the Installer tab after installing<br />"You need FreeSO and The Sims Online installed to launch the game"
Please make sure you are using at least version 1.9.0, in which this has been addressed.
<br /><br />

## **"End of central directory signature not found" when installing a component**<br />
Please update to version 1.9.1 which addresses this issue. If you already have version 1.9.1 and are encountering this issue, then reinstall the launcher from https://beta.freeso.org, as it was released as a silent patch only for new downloads.

## **Optional components do not have the green checkmark**<br />
Optional components are not supposed to have a green checkmark when installed.

## EPERM: operation not permitted
Occurs when some other program/process temporarily has exclusive access to a file, and the launcher is also trying to use it.

This can happen, for example, when installing the remesh package while having FreeSO open. Some antivirus can also block access to files while scanning.

Make sure FreeSO is closed whenever you are performing installations.

As a last resort, rebooting your computer will most likely end the process that is keeping hold of the file and solve the problem.

# macOS
## **"FreeSO Launcher" cannot be opened because the developer cannot be verified**<br />
On macOS, when trying to open the launcher for the first time, this window might appear:
<div align="center">
<img src="https://user-images.githubusercontent.com/35347872/234024426-64857f5a-558a-4e0a-af86-ca5b6c42ca3e.png" data-canonical-src="https://user-images.githubusercontent.com/35347872/234024785-5c5dd333-dfc0-4c5d-9d3a-3c2bde1cab13.png" width="250" />
</div>

This is because the launcher is not signed. Signing applications costs developers hundreds of dollars and &ndash; for an open-source project &ndash; it is not viable. However, rest assured that the launcher is safe to run, and the source code is publicly available in this repository to be reviewed if necessary.

To be able to open the launcher, you need to first click Cancel in the first window, and then you need to go to your Mac System Preferences > Security & Privacy and click "Open Anyway"
<div align="center">
<img src="https://user-images.githubusercontent.com/35347872/234024785-5c5dd333-dfc0-4c5d-9d3a-3c2bde1cab13.png" data-canonical-src="https://user-images.githubusercontent.com/35347872/234024785-5c5dd333-dfc0-4c5d-9d3a-3c2bde1cab13.png" width="400" />
</div>


Apple's official guide: https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unidentified-developer-mh40616/mac

## **Can I use Simitone on Mac or Linux?**
Yes. For Simitone to work on Mac or Linux via the launcher, you need two things:
- A copy of The Sims Complete Collection in ~/Library/Application Support/FreeSO Launcher/GameComponents/The Sims (macOS) or ~/f/GameComponents/. You can copy your folder from a Windows installation and put it there.
- Simitone itself. You can download it from the launcher.

## **The Mono install is taking a long time. Is it stuck?**<br/>
Mono will take a few minutes to install depending on your computer. It is normal and should be left to finish.

## **I have to force-close FreeSO when I close the game from the traffic light controls**<br/>
This is a known issue and shouldn't bring any problems. Just force-close the game. A way to avoid this is to exit from the game itself instead of the traffic light controls.

## **Does Discord Rich Presence work with the Mac version?**
Yes. If your Discord isn't currently showing the game's Rich Presence, please try re-downloading the Mac extras from the Installer tab.

## **Does TTS (Text-to-speech) work on Mac?**
No. TTS only works in the Windows version of the game.

## **Does FreeSO work on the new Apple M1 systems?**<br/>
Yes, FreeSO works without major issues on M1. If you seem to have problems on new Apple hardware, make sure to [submit a GitHub issue](https://github.com/ItsSim/fsolauncher/issues) so we can look into it.

# Linux (Debian-based distros)
## **What launcher version supports Linux?**<br/>

Linux support (for Debian distros) was added in version 1.12.x. You can find the latest releases [here](https://github.com/ItsSim/fsolauncher/releases).