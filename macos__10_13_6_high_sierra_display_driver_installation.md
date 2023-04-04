# MacOS: 10.13.6 High Sierra Display Driver Installation

If you would like to download and install j5create USB display driver for High Sierra 10.13.6, ensure the j5create USB display adapter is not connected to the computer and please do the following:  


  1. Please click on the link below to download the driver install file:  
  
[https://download.j5create.com/driver/USB_Display_Adapters_Mac_Driver/download.php][1]

After downloading the file through the link above, please ensure the j5create device is **NOT **connected to the computer, then perform the steps below:  


In order to uninstall the Display Driver software for the j5create USB adapter,

  1. Open **Finder**, then select **Downloads**
  2. Locate and** **double-click on the file folder labeled as: “**j5Create_USB_Display&Ethernet_Driver_macOS11-12_20211119.dmg**”
  3. Double click on the **uninstall-usb-display-driver.command **file
  4. If you should see a message that says **“uninstall-usb-display-driver.command” cannot be opened because it is from an unidentified developer." **please select **"OK" **and do the following. 

    1. Click the Apple Icon button in the top left hand corner of the screen and select "**System Preferences**"
    2. Select "**Security and Privacy**" 
    3. Select the **General** tab from the options at the top.
    4. Click on the **Padlock** in the bottom left corner of the window and type in your password when prompted.
    5. At the bottom of the screen you should see a message that says **"uninstall-...er.command" was blocked from use because it is not from an identified developer." **If you see this message then select** "Open Anyway"**

  
4. You may see another message that says "**macOS cannot verify the developer of “uninstall-usb-display-driver.command”. Are you sure you want to open it?" **Please select** "Open"  
**   
5.** **If you see a message that says **"The application “USB Display Device” is hosting system extensions. These extensions will be removed if you continue." **please select** "Continue". **If a message from finder pops up then please type in your password and select **"Ok"  
**  
6.** **A terminal window should appear that has a** "Password:" **field at the bottom of the message. Please type in your password.** Please Note that when typing in the window it will not show you what you are typing but it is typing in the background. **Once completed please press the "return" or "enter" key on your keyboard.  
** **  
7.** **Once you see "**process complete**" please click on the "A**pple Icon" **in the top left corner and select **"Restart"  
  
Once restarted do the following:**  


  1. Open **Finder**, then select **Downloads**
  2. Locate and** **double-click on the file folder labeled as: "**J5Create**_...**dmg**"
  3. From the "**J5Create**_...**dmg" **file folder, locate and **right-click (2-finger click on trackpad)** on the file, "**J5Create_...pkg**" and select "**Open**"  
*If you do not see the "Open" option, right-click on the "**J5Create_...pkg**" file once more.
  4. Proceed through the installation process to completion, i.e. select "Continue", "Install", and enter your password when prompted.  
* _You might need to bring the Installer window to the front, as it may be hidden behind another window._  
  
_During the installation process, you may see a prompt stating, "_**_System Extension Blocked_**_". _  

  5. From this prompt, select **Open Security Preferences**
  6. Click on the padlock, in the lower left corner of the window, and enter your user login password then select Unlock
  7. Select **Allow**, from "**_Magic Control Technology Corp._**" and"**_ASIX ELECTRONICS CORPORATION_**", then close the padlock and reboot the computer, once this is done please return the to Installer window.
  8. Wait, approx. 1-2 minutes, for the installation to finish, then select "**Restart**" to complete the installation and restart the computer.

Once the computer is back up, you will need to finish configuring the settings on your Mac to allow for the j5create USB adapter to function . Please connect the j5create USB display adapter into the computer, then connect the video cable into the video OUT port on the j5create adapter and into the video IN port on the display. Power on the display and ensure that the display is on the correct input mode, i.e. on VGA, HDMI, DVI.

* * *

A few functional limitations that you can expect:  
  
- Maximum # of USB display(s): 1 Extended or Mirrored  
- Higher minimum system requirements *  
- “Show mirroring options in the menu bar when available” must be checked in Display preferences.  
- Screen Rotation is not supported.  
- Clam shell mode is not supported for MacBooks.  
- May require multiple disconnect/reconnects to get display to activate  
- After waking from sleep, may require disconnect/reconnect to get display to reactivate  
* System **must **support Apple AirPlay® (at least mid-2011 Apple® Mac Computer); System **must **have macOS High Sierra 10.13.6 installed; System _should _support OpenCL/Metal 2  


_Please note: _

_Due to the current state of macOS High Sierra 10.13.6, we are unable to guarantee full compatibility.  
As far as we have been able to determine, these limitations are due to changes made within the macOS High Sierra 10.13.6 operating system and may not be resolvable._

   [1]: https://download.j5create.com/driver/USB_Display_Adapters_Mac_Driver/download.php

