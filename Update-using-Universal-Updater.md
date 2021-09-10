# Windows 10 Mobile Build 16212 Upgrade Guide (Universal Updater).

## Currently work in progress/not complete. Updates will be applied frequently to this guide

*Very important note to acknowledge:*
*This is still PROOF OF CONCEPT, You will encounter some bugs/issues/lack of features! this is not a Daily Driver build!* 

I will not be responsible for any damage done to devices, as with all test builds there is a risk.

**The 16212 update cabs are hosted by me on Dropbox/Mega, if you have issues with dead links let me know so I can fix the links and updater lists**



### Please read [Known Issues (WIP)](https://github.com/Empyreal96/W10M-16212-Guides/wiki/Known-Issues) before continuing.

### Tools needed:

- [Universal Updater](https://www.youtube.com/watch?v=pFM27v2jCHk&ab_channel=WindOSFone) 

- 16212 Cab Pack  (https://mega.nz/folder/4gIjAI6A#XjA5H3oP46pTZBhe2U1wgw) either rs_xbox or rs_iot)

- iutool/getdulogs for if errors happen

- Bootloader Locked (Relocking won't work, flash FFU and start from there if you are Unlocked)

- Deploy from W10M build 10.0.14393.1066+

- Download [Production Signed Developer Menu](https://www.dropbox.com/s/fc207899up9hvci/developermenu.efi?dl=1), [Flight Signing Enabler Script](https://github.com/Empyreal96/W10M-16212-Guides/blob/main/SimpleFlightEnabler.zip?raw=true) and [RCS Feature Removal cab](https://www.dropbox.com/s/5yhu9jxg2ziy1wl/Microsoft.MS_RCS_FEATURE_PACK.MainOS.cab?dl=1)

  

## Notes:

- I recommend copying all cabs in your chosen pack into a single folder. i.e: copy the contents of "Merged" "mobilecore" and "retail"  into a single folder.
- I recommend removing the 3 Platform Manifest cabs mentioned below from your cab pack for ease. 
- A Hard reset is required to make Microsoft Edge work, but breaks Action Center and Developer Mode being active
- Upgrading to 16212 with CShell XAML will cause any applications previously installed to not show on the Start menu. Only 'New' apps show
- Microsoft Store does NOT work, we've tried several versions and no joy
- Developer Mode cannot be toggled through settings
- Text artifacts will occur on non en-US locale
- No Silverlight (XAP) support
- Use Device Portal to install an app like Interop, W10M Group App or UWP Package Installer to make installing apps easier
- There is no Notification Gesture. tap the Notification bar to open.
- If you are using Windows 8/8.1 and not using the Flight Enabler Script, you need [this bcdedit.exe from Windows 10](https://www.dropbox.com/s/8b95f9domg5sjkf/bcdedit.exe?dl=1)
- Root Access is not yet supported
- **DO NOT UNLOCK BOOTLOADER ONCE UPGRADED TO 16212, YOU WILL GET BSOD.**

*In Continuum Mode*
- If you connect to continnum and also keep using phone, the continuum start menu will be extremely buggy, and the phone start will also be glitch. (Restarting is the only solution)
- If you start to open more than 5/6 apps in Continuum, there is a high chance it will crash and reboot the continuum session loosing all work/progress.
- Resizing Windows are possible but resizing indicator which is shown when moving the cursor to corners of app container isn't shown.
- Microsoft office apps were not resizable from some tests.

# Finding out what Guide to follow
Use [This RCS Checker Script](https://github.com/Empyreal96/W10M-16212-Guides/raw/main/RCS_Checker.zip) to tell you if RCS (Rich Communication Services) Feature Pack is installed.
- Plug device in to PC
- Launch 'RCS_Checker.bat' as Administrator
- Wait for result to print on-screen


## Non-RCS Feature Devices:

- Flash original FFU
- Upgrade to **14393.1066+**
- Interop Unlock your device and enable System access over MTP USB **or** deploy [Storage Explorer XAP](https://www.dropbox.com/s/90ca5ijef1tw9kb/Storage_Explorer.xap?dl=0) if you cannot use MTP
- Navigate to `C:\EFIESP\Windows\System32\Boot` on the device and copy/replace `resetphone.efi` with the Production Dev Menu , backing up the original file.
- Shut Down the Device, when the manufacturer logo is shown, keep pressing **Volume -** button until Developer menu appears, then use **Power** button to select **USB Mass Storage Mode**
- Extract and run as Administrator [Flight Signing Enabler Script](https://github.com/Empyreal96/W10M-16212-Guides/blob/main/SimpleFlightEnabler.zip?raw=true) 
- Set date to 2nd June 2017. Enable Developer Mode BEFORE updating to allow installing Apps after.
- Open Universal Updater and connect you Phone
- Then choose to Manually select files. Find where you keep 16212 cabs
- Wait for packages to filter to the Updater
- **Before sending update to the device**: Copy the Shell cabs to the Universal Updater\device\Packages directory for your phone. (More on this below).
- **Before sending update to the device**:  Make sure these 3 are NOT going to be pushed to the phone (*read notes for a tip*)
  - `Microsoft.MICROSOFTPHONEFM.PlatformManifest.EFIESP.cab`
    `Microsoft.MICROSOFTPHONEFM.PlatformManifest.MainOS.cab`
    `Microsoft.MICROSOFTPHONEFM.PlatformManifest.UpdateOS.cab`
- Continue and the Update should be pushed to the device and install.

### Suggested Post-Install Actions/Notes
- Interop Unlock is recommended, Interop Tools Beta v1.9 works atm
- If the Production Developer Menu didn't persist after Update, Interop Unlock and re-copy it as above.
- If you need to enable Developer Mode and have access to Mass Storage Mode, Use the [16212_Patches Script](https://github.com/Empyreal96/W10M-16212-Guides/raw/main/16212_Patch.cmd) to manually enable Developer Mode
- Use Device Portal over USB/Local Wifi to Install Interop Tools or W10M Group App to allow App Installation on device. Windows App Installer doesn't show/work.
- After connecting to the Internet, some Apps will still update/install. This can take a while so let the phone complete app installation for better results.

## RCS Feature Devices:

- Flash original FFU
- Interop Unlock your device and enable System access over MTP USB or deploy [Storage Explorer XAP](https://www.dropbox.com/s/90ca5ijef1tw9kb/Storage_Explorer.xap?dl=0).
- Navigate to `C:\EFIESP\Windows\System32\Boot` on the device and copy/replace `resetphone.efi` with the Production Dev Menu 
- Shut Down the Device, when the manufacturer logo is shown, keep pressing **Volume -** button until Developer menu appears, then use **Power** button to select **USB Mass Storage Mode**
- Extract and run as Administrator [Flight Signing Enabler Script](https://github.com/Empyreal96/W10M-16212-Guides/blob/main/SimpleFlightEnabler.zip?raw=true) 
- Set Date to **4th August 2016**
- Manually update to **14393.1066** including the **RCS Removal cab** when you push the update.. make sure to remove `Microsoft.MS_RCS_FEATURE_PACK.MainOS.cab` if it's already in your 14393 cab folder before deploying. Replace if it asks.
- After Updating to set date to 2nd June 2017. Enable Developer Mode BEFORE updating to allow installing Apps after.
- Open Universal Updater and connect you Phone
- Then choose to Manually select files. Find where you keep 16212 cabs
- Wait for packages to filter to the Updater
- **Before sending update to the device**: Copy the Shell cabs to the Phone Updater/Universal Updater Packages directory for your phone. (More on this below).
- **Before sending update to the device**:  Make sure these 3 are NOT going to be pushed to the phone
  - `Microsoft.MICROSOFTPHONEFM.PlatformManifest.EFIESP.cab`
    `Microsoft.MICROSOFTPHONEFM.PlatformManifest.MainOS.cab`
    `Microsoft.MICROSOFTPHONEFM.PlatformManifest.UpdateOS.cab`
- Continue and the Update should be pushed to the device and install.

### Suggested Post-Install Actions/Notes
- Interop Unlock is recommended, Interop Tools Beta v1.9 works atm
- If the Production Developer Menu didn't persist after Update, Interop Unlock and re-copy it as above.
- If you need to enable Developer Mode and have access to Mass Storage Mode, Use the [16212_Patches Script](https://github.com/Empyreal96/W10M-16212-Guides/raw/main/16212_Patch.cmd) to manually enable Developer Mode
- Use Device Portal over USB/Local Wifi to Install Interop Tools or W10M Group App to allow App Installation on device. Windows App Installer doesn't show/work.
- After connecting to the Internet, some Apps will still update/install. This can take a while so let the phone complete app installation for better results.


### Errors:

If you receive error Preparing the update in the phone, send your "ImgUpd*.log" files:

- Open iutool's folder in Admin Command Prompt
- `getdulogs -o .\DevLogs.cab && .\DevLogs.cab`
- Explorer will open the log cab, extract ImgUpd*.log(s), then send here.
- If you boot to a black screen (bootloop) you may have left the Platform Manifests, restore with WPInternals.

  

## Update Errors
For a full list of iutool errors, go [here](https://docs.microsoft.com/en-us/previous-versions//mt131833(v=vs.85)?redirectedfrom=MSDN)

- **0x800b010a = Signature Verification Issue**: enable flight signing
- **0x800b0101 = Incorrect Date and Time**: Change date
- **0x80188306 = File Collision Detected or Files Not Found**: Include the RCS cab when updating to 14393 and/or Make sure cab list is complete and matches InstalledPackages.csv.



## Shell Cabs:

We can choose from 3 Packages: CShell XAML, CShell Splash, and Splash Shell. It's down to you what you want, just don't apply all 3 shells! These are located in the "Merged" folder of the Downloaded Pack

- Splash Shell - This is what everyone already uses, this is the 'normal'/'default' Start menu for W10M 15254 and below

  ````
  Microsoft.MS_SPLASHSHELL.MainOS.cab
  ````

- CShell XAML - This is the CShell based on XAML start, it includes a new Action Center, Start Menu interactions etc.

      Microsoft.MS_CSHELL.MainOS.cab
      Microsoft.MS_CSHELL.MainOS_Lang_en-US.cab
      Microsoft.MS_CSHELLXAMLSTART.MainOS.cab

- CShell Splash - This is based on Splash Shell but includes some small visual differences from CShell XAML, just no extra features.

  ```
  Microsoft.MS_CSHELL.MainOS.cab
  Microsoft.MS_CSHELL.MainOS_Lang_en-US.cab
  Microsoft.MS_CSHELLSPLASHSTART.MainOS.cab
  ```

  


