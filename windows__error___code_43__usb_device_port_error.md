# Windows: Error: “Code 43” USB Device Port Error

**_Cause:_**  
Generated when [Device Manager][1] stops a hardware device because the hardware reported to Windows that it's having some kind of unspecified problem.  
could mean there's a true hardware problem or it could simply mean that there's a driver error that Windows can't identify as such but that the hardware is being affected by it.  
  
**_Possible Fixes:_**

  1. If a USB device is generating the Code 43 error, uninstall _every device_ under the Universal Serial Bus controllers hardware category in Device Manager as part of the driver reinstall. This includes any USB Mass Storage Device, USB Host Controller, and USB Root Hub.
  2. Update Drivers, the latest Windows service pack, and BIOS

   [1]: https://www.lifewire.com/device-manager-2625860

