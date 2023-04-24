# Microsoft Windows
## "Windows protected your PC"
On Windows, when trying to open the launcher for the first time, this window might appear:

<img src="https://user-images.githubusercontent.com/35347872/234026326-a13d9549-4799-472c-8d86-6ec44dac31ee.png" data-canonical-src="https://user-images.githubusercontent.com/35347872/234026326-a13d9549-4799-472c-8d86-6ec44dac31ee.png" width="300" />

This is because the launcher is not signed. Signing applications costs developers hundreds of dollars and &ndash; for an open-source project &ndash; it is not viable. However, rest assured that the launcher is safe to run, and the source code is publicly available in this repository to be reviewed if necessary.

To be able to open the launcher, you need to click "More info" and then "Run anyway"

<img src="https://user-images.githubusercontent.com/35347872/234026408-3aaedef7-c327-4711-8d22-bc628cae5fd4.png" data-canonical-src="https://user-images.githubusercontent.com/35347872/234026408-3aaedef7-c327-4711-8d22-bc628cae5fd4.png" width="300" />

## I can't run the game because the launcher does not detect the components as installed
## No green check marks in the Installer tab<br />
This seems to happen to very few people, but it indicates a problem when trying to access your Windows Registry most likely due to some permissions rule or sandboxing. **Please make sure you have whitelisted FreeSO Launcher in your antivirus or disabled it if it is persistent**. After installing everything you should be able to turn your antivirus back on.<br/><br/>
Alternatively, you could just run FreeSO.exe from the FreeSO installation folder (by default `C:/Program Files/FreeSO/FreeSO.exe`). **Right click it and Run as Administrator**.
<br/><br/>If this happens to you, I would like to debug it with you. Please [submit a GitHub issue](https://github.com/ItsSim/fsolauncher/issues) so we can look into it.<br />
> **UPDATE:** A way to work around this is to install every component in its default folder. When the file chooser pops up to choose a folder, don’t change or choose anything, just click the "Install here" button for each component.

<img src="https://i.imgur.com/SBECy6a.png" data-canonical-src="https://i.imgur.com/SBECy6a.png" width="600" />
<br /><br />

## **"End of central directory signature not found" when installing a component**<br />
This means your download was cut short and corrupted as a result. Make sure you do not have any software that may be blocking downloads (some antiviruses and firewalls do this). If it's due to our servers, it should resolve itself if you try to download the component for a second or third time.<br /><br />
In some cases, people don't have access to the launcher's resource central. You can test this out by opening https://beta.freeso.org/LauncherResourceCentral in your browser. If it loads and shows a list, then you're OK. If you can't connect to it, then your network is blocking it.

## **Optional components do not have the green checkmark**<br />
Optional components are not supposed to have a green checkmark when installed, so don't look for them.

# macOS X
## **"FreeSO Launcher" cannot be opened because the develop cannot be verified**<br />
On macOS, when trying to open the launcher for the first time, this window might appear:

![image](https://user-images.githubusercontent.com/35347872/234024426-64857f5a-558a-4e0a-af86-ca5b6c42ca3e.png)

This is because the launcher is not signed. Signing applications costs developers hundreds of dollars and &ndash; for an open-source project &ndash; it is not viable. However, rest assured that the launcher is safe to run, and the source code is publicly available in this repository to be reviewed if necessary.

To be able to open the launcher, you need to go to your Mac System Preferences > Security & Privacy and click "Open Anyway"

<img src="https://user-images.githubusercontent.com/35347872/234024785-5c5dd333-dfc0-4c5d-9d3a-3c2bde1cab13.png" data-canonical-src="https://user-images.githubusercontent.com/35347872/234024785-5c5dd333-dfc0-4c5d-9d3a-3c2bde1cab13.png" width="400" />

## **The Mono install is taking a long time. Is it stuck?**<br/>
Mono will take a few minutes to install depending on your computer. It is normal and should be left to finish.

## **I have to force-close FreeSO when I close the game from the traffic light controls.**<br/>
This is a known issue and shouldn't bring any problems. Just force-close the game. A way to avoid this is to exit from the game itself instead of the traffic light controls.

## **Does FreeSO work on the new Apple M1 systems?**<br/>
Yes, FreeSO works without major issues on M1. If you seem to have problems on new Apple hardware, make sure to [submit a GitHub issue](https://github.com/ItsSim/fsolauncher/issues) so we can look into it.