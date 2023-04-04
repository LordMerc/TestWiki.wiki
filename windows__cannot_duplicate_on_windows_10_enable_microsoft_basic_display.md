# Windows: Cannot Duplicate on Windows 10/ Enable Microsoft Basic Display

j5create USB display adapters are capable of allowing you to connect a secondary display to either duplicate or extend the display.  
  
Based on the description of the issue that you have provided, unable to duplicate, it is likely that your computer does not fully support the latest Windows 10 update, more specifically being your dedicated graphics card. If the dedicated graphics adapter is using an outdated graphics driver, you will experience limited functionality with the Windows 10 update, which in turn will limit the functionality of the j5create USB display adapter. This is mainly due to the fact that the j5create USB display adapter will work off of the resources of the dedicated graphics adapter of the computer.

I recommend that you visit the computer manufacturer's driver support page to determine if there are any driver updates for your computer.

  
Dell: [https://www.dell.com/support/home/us/en/04?app=drivers][1]  
  
Lenovo: [https://support.lenovo.com/us/en/][2]  
  
HP: [https://support.hp.com/us-en/drivers/laptops][3]  
  
Etc.,  


* * *

  
Alternatively, I recommend that you update your computer's internal graphics card driver so that it is using the back-up Microsoft Basic Display Adapter.  
In order to update your computer's dedicated graphic driver:  
1. Right-Click on Windows 10 Start button, select Device Manager.  
2. From the Device Manager, locate and extend the Display adapters category  
3. Right-click on the dedicated graphics device, i.e. Intel HD Graphics, Nvidia, etc., listed under Display adapters  
4. Left-click "Update Driver Software...", from the context  
5. Select "Browse My Computer...."  
6. Select "Let pick from a list..."  
7. Select "Microsoft Basic Display Adapter" from the list.  
8. Restart your computer after the update has completed.  
  
After configuring the display adapter to use the Microsoft Basic Display Adapter graphics device, right-click on the the computer desktop background then select Display Settings. Under Multiple displays, select "Duplicate these display", then Keep changes.  
  
Please let us know if we may be of any further assistance.  
  
Sincerely,

   [1]: https://www.dell.com/support/home/us/en/04?app=drivers
   [2]: https://support.lenovo.com/us/en/
   [3]: https://support.hp.com/us-en/drivers/laptops

