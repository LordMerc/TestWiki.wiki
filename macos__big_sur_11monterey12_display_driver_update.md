# macOS: Big Sur 11/Monterey12 Display Driver Update

In order to get the j5create adapter working, it will require that we install the new j5create Display device driver.  
**Please disconnect your j5create device if it is connected before continuing on to the installation process.**

Before we install the driver software, you will need to uninstall the old driver (if you have previously installed a driver from j5create) and then install the latest driver software. If you have not previously installed the device driver software, you may skip the Uninstallation Instructions and proceed to the Installation Instructions.  


Please start by clicking the following link:

**[https://download.j5create.com/driver/USB_Display_Adapters_Mac_Driver_11andLater/download.php][1]**

#### _Uninstallation Instructions_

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
7.** **Once you see "**process complete**" please click on the "A**pple Icon" **in the top left corner and select **"Restart"**  
  
  
  
_**Driver Installation steps:**_

1. Open the **Finder** application  


2. Select “**Downloads**”  


3. Locate and double click on the file labeled: ““**j5Create_USB_Display&Ethernet_Driver_macOS11-12_20211119.dmg**”"

**4. **Please** right-click (2-finger click **for MacBook® Trackpad**) “j5create_Video_Adapter_Driver_3.5-2021-11-14.pkg” **file **(**_This is the macOS 12 Display driver installer_.**), **select **Open**

5. Proceed through the installation process to completion, i.e select “**continue**”, “**install**”, and enter your password when prompted  
  
6. You will be prompted that our driver will be blocked (**Magic Control Technology Corporation**) during the installation  
(**Note:** The installation might complete but do not restart until you allow the driver through)

** **

**Note: If you do not see this prompt then please do the following after the installation has finished:**

**1) Go to System preferences**

**2) Select Security and privacy**

**3) Go to the General tab in Security and Privacy**

**4) Continue with Step #8**  


7. Select the "**Open System Preferences**" button to take you to the "**Security & Privacy**" settings.  
  
8. Under the "**General**" tab you will find a message at the bottom of the window that states "**System software from developer “Magic Control Technology Corporation “ has been updated.....**..".

9. Make sure to unlock the padlock at the bottom left-hand corner of the screen to make changes (**enter admin password**) and to select "**Allow**" next to the message mentioned above  
  
10. Once this is completed, you will be prompted to restart your computer. A window will appear, please select "**Not Now**" and then click the driver installation window option "**Restart**" instead.  
  
11. After you have logged back into the computer, connect your device to the Mac computer and your video cables to the display/monitor once the mac computer is back up. Also ensure that your display/monitor is on the correct video input as well.

12. A "**USB DISPLAY DEVICE**" notification will appear in the upper right corner of the system Please be sure to click on the icon and select “**Allow**”.  
  
13. The "**USB Display device**" Application should also open automatically. If it does not appear, please find the application on the Mac computers dock or Launchpad to access the app.  
  
**Note: In this window you may see the device with a red dot next to it saying that the driver has not been matched. This is normal.**

14. Next click on the "**Activate USB Display Driver**" button located at the bottom right-hand corner of the window.  
  
15. You may be prompted to allow the application. If you are prompted, please select "Open System Preferences" and Under the "General" tab you will find a message at the bottom of the window that states "**System software from application “USB Display Device” was blocked from loading.**” If the prompt does not appear please go back to the security and privacy screen and check for a message at the bottom of the general tab again(see the allowing the driver instructions below step #6)  
  
16. Make sure to unlock the padlock at the bottom left-hand corner of the window to make changes (**enter admin password**) and to select "**Allow**" next to the message mentioned above. **(You should not have to restart your computer but please do if prompted)**

17. An Authentication message may appear again, click "**Open System Preferences**" under the "**Screen Recording**'' message, If this message does not appear, please reconnect the adapter. If the message still does not appear, ensure to check your Security & Privacy settings. Go to your **Apple Icon** > **System Preferences** > **Security & Privacy **> **Privacy tab** > S**creen Recording** > Check if "**DJTVirtualDisplayDriver**'' is there and has a checkmark next to it. If it does not have a check mark then please place a checkmark next to it and if a check mark is already there then please uncheck it and re check the box. Then disconnect and reconnect the j5create adapter. When reconnecting please keep an eye on the mac screen to see if it "blinks''(goes black and then turns back on). This normally shows that the mac is recognizing that another display has been recognized and is trying to push a display to it.

  
Once these steps have been completed, you should now see the desktop background and the display should now be ready to use!  
  
Please let us know if you encounter any problems and we will work quickly to have the issue resolved.  
  
Thank you,

   [1]: https://download.j5create.com/driver/USB_Display_Adapters_Mac_Driver_11andLater/download.php

