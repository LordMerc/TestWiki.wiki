# macOS: Disabled Software Display Adapter

Based on the System Report file that you provided, I have determined that the issue you are experiencing is due to the fact that the j5create display driver is currently being disabled.

In order to get the j5create adapter working, it will require that we reinstall the j5create device driver and manually allow the driver.

  1. Please click on the link below to download the driver install file:  
[**j5create USB Display Driver for MacOS**][1]  

  2. Open **Finder**, then select **Downloads**
  3. Locate and** **double-click on the file folder labeled as: "**J5Create**_...**dmg**"
  4. From the "**J5Create**_...**dmg" **file folder, locate and **right-click (**2-finger click on trackpad**)** on the file, "**J5Create_...pkg**" and select "**Open**"  
*If you do not see the "Open" option, right-click on the "**J5Create_...pkg**" file once more.
  5. Proceed through the installation process to completion, i.e. select "Continue", "Install", and enter your password when prompted.  
_* You might need to bring the Installer window to the front, as it may be hidden behind another window._  
  
During the installation process, you should see a prompt stating, "**_System Extension Blocked_**_".  
Note: If you have previously installed j5create software, you might not see this prompt, in this case process to step # 8.  
_
  6. _From this prompt, select **Open Security Preferences**_
  7. _Click on the padlock, in the lower left corner of the window, and enter your user login password then select Unlock_
  8. _Select **Allow**, from "**_Magic Control Technology Corp._**", then close the padlock and return the to Installer window._
  9. _Wait, approx. 1-2 minutes, for the installation to finish, then select "**Restart**" to complete the installation and restart the computer._  
  
  


__**Immediately after installing the device driver and restarting the computer, please do the following:**__  
_Connect the j5create USB adapter into a USB port directly on the computer. Connect a video cable into the video OUT port on the j5create adapter and into the video IN port on the display. Ensure the display is powered on and on the correct input source i.e. HDMI, DP, VGA, etc_  
  
_A prompt stating, "**DJTVirtualDisplayAgent**" would like to..." should appear._  
_Select **Open System Preferences** Check-Mark the box for "**DJTVirtualDisplayAgent**" Disconnect then reconnect the j5create USB adapter into a port directly on the computer. _

_ _

_After the computer has rebooted, please connect the USB display adapter into the computer, then connect the video cable into the display and into the adapter._

_Thank you very much for your patience and understanding!_

_ _

_Sincerely,_

   [1]: http://download.j5create.com/driver/USB_Display_Adapters_Mac_Driver/download.php

