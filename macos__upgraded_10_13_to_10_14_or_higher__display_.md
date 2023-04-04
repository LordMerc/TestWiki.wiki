# macOS: Upgraded 10.13 to 10.14 or higher (display)

If you previously had the beta driver for your j5create adapter, on macOS 10.13 High Sierra, and you are now trying to use the same adapter on macOS 10.14 Mojave or higher, we must fully remove the beta drivers from the computer then reinstall the correct driver version for macOS 10.14 Mojave or higher.

In order to get started, we must first uninstall the previously used beta drivers.

Please uninstall the driver software for the j5create USB display adapter by doing the following:

1. Click on the desktop background

2. In the upper left-corner of the display, locate and select "Go" then select "Computer".

3. Select "Macintosh HD".

4. Select "Library".

5. Select "Extensions".

6. Find the following: "AX88179_178a,kext" "MCT_trigger2.kext", "Trigger5Core.kext", "DJTVirtualDisplayDriver", "MCTTrigger6USB" and/or "MCTTriggerGraphics.plugin.

7. If any of these files exist, drag each of them to the trashcan.

8. Click the Apple Menu icon, in the left-corner of the display, and select "Shut Down..."

9. Press the computer power button to power the computer on.

  


After you have removed the beta driver for the j5create adapter from the computer, we will now need to download and install the correct driver version for your adapter on macOS 10.14 Mojave.

In order to download and install the correct driver for your device, please follow the steps below:

  1. Please click on the link below to download the driver install file:

  2. [j5create USB Display Adapter Driver for macOS][1]

  3. Open Finder, then select Downloads

  4. Locate and double-click the file labeled as: "j5..."

  5. From the installer window, double-click the option "v2.1..." , from along the left-pane

  6. Proceed through the installation process to completion, i.e. select "Continue", "Install", and enter your password when prompted.

  7. Select "Restart" to complete the installation and restart the computer.

  8. Immediately after the computer has rebooted, look under System Preferences > Security & Privacy > General, to determine if the kernel extension for our driver was blocked. If the driver has been blocked, you may see multiple messages stating"System software from developer "Magic Control Technology", "WEI LU SU" and/or "Philip Jordan" was blocked from loading.", and the option to select "Allow". If so, you will need to select "Allow" to enable our drivers.

  9. Click the Apple Menu icon, in the left-corner of the display, and select "Shut Down..."

  10. Press the computer power button to power the computer on.

Finally, after the computer has been fully powered on, plug the display adapter into a USB port directly on the computer, then connect the video cable into the video OUT port on the j5create adapter and into the video IN port on the display. Power on the display and ensure that the display is on the correct input mode, i.e. on VGA, HDMI, DVI. From here, on the connected display, you should see the desktop background and the display should now be ready to use.

Please let us know if you encounter any problems and we will work quickly to have the issue resolved.

  


Thank you very much for your patience and understanding!

   [1]: https://download.j5create.com/driver/USB_Display_Adapters_Mac_Driver_10.9-10.15/download.php

