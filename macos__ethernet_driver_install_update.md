# macOS: Ethernet Driver Install Update

In order to get the j5create adapter working, it will require that we install the j5create device driver and allow the driver.

  1. Please click on the link below to download the driver install file:  
[**j5create USB Ethernet macOS Driver**][1]  

  2. Open Finder, then select Downloads
  3. Locate and double-click the file folder labeled as: "**AX88179_**...**dmg**"
  4. From the "**AX88179_**...**dmg**" file folder, locate and **right-click** (**2-finger click on trackpad**) on the file, "**AX88179_178A_v2.14.0**" and select "**Open**"  
*If you do not see the "**Open**" option, right-click on the file "**AX88179_178A_v2.14.0****"** once again, and select "**Open"** to initiate the installer
  5. Proceed through the installation process to completion, i.e. select "Continue", "Install", and enter your password when prompted.  
_**Note**: If you receive a prompt that mentions "Legacy System Extension", you may select **OK **and disregard it._
  6. Select **Restart** to complete the installation and restart the computer.

**Immediately after installing the device driver and restarting the computer, please do the following if you are on MacOS 10.13 or higher**:

  1. Open System Preferences > Security & Privacy > General, to determine if the kernel extension for our driver was blocked.
  2. If the driver has been blocked, you may see a message stating "System software from developer "**ASIX ELECTRONICS CORPORATION**" was blocked from loading.", and the option to select "Allow".
  3. If so, select "**Allow**" to enable our driver.
  4. Restart the computer

After the computer has rebooted, please connect the USB Ethernet adapter directly into the computer, then connect the Ethernet cable into the network hardware, i.e. modem/router/switch, and into the j5create Ethernet adapter.

Once everything has been connected, access System Preferences > Network. From this location, look along the left-pane to locate "**AX88179**..." and verify that the status of the network connection is "Connected".

Please let me know if you require any additional assistance.

Thank you very much for your patience and understanding!

   [1]: https://download.j5create.com/driver/USB_3.0_Ethernet/download.php

