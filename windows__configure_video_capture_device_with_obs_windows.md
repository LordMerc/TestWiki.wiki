# Windows: Configure Video Capture Device with OBS Windows

In order to configure your j5create USB Video Capture device, we recommend that you download and use the video streaming and recording program Open Broadcaster Software (OBS). OBS is a free to use program that aids in the process of streaming, to sources such as Twitch.tv, Youtube, Mixer, etc., and recording video and audio sources directly to your computer.

OBS can be downloaded from the following link: https://obsproject.com/

From the link, click the **Windows **button to download the installer for Windows..  
After you have downloaded the Windows installer, run the installer to completion.  
Launch the OBS application and run the Auto-Configuration Wizard.

  
If you have not already, connect the the j5create Video Capture adapter device to the computer.

Connect the included USB-C cable into the USB 3.0 Type-C port on the j5create device, then connect the other end of the USB cable directly into the computer.

After connecting the j5create device to the computer, connect an HDMI cable from the HDMI output device (Xbox® One, PS4®, Nintendo Switch™, DSLR camera) into the "HDMI Input" port on the j5create device.

From here, we must configure the j5create USB Video Capture device through OBS.

Open OBS, if it is not already.  
Under "**Sources**", you will see a "**+**" button to add a new source.

Select **+**.

​![][1]​

​​​

After selecting **+**, you should see a list of sources possible to add. In this case, we will be adding a **Video Capture Device**.  


​​​​![][2]​

From here, we will select "**Create new**" and name the source something identifiable, i.e. Video Capture Device, Game Console, JVA04, etc. make sure that **"Make source visible" **is** checked**, then select **OK**.  
  
​​![][3]​  
​​

After selecting OK, you will now be able to choose the video capture device.  
Click on the "**Device**" drop-down and select "**J5-CAPTURE**".  
For the time, leave the "**Resolution/FPS Typ**e" drop-down set to **Device Default**.

_This can be changed later to optimize the quality of the recording._

![][4]​

NOTE:  
If you would also like to record audio from the HDMI output device through this single source, scroll down to the bottom of the "Properties for "Video Capture Device" window.  
Next to "Audio Output Mode", select Output desktop audio (*) from the drop-down

Check-mark the box, "Use custom audio device" and select (J5-AUDIO) from the drop-down menu.

​![][5]​

  
Select **OK**.  
​  


After selecting **OK**, close then re-open OBS.  
At this point you should now see the HDMI output device video feed displayed in the OBS window as a source.

​​![][6]​

   [1]: https://j5createticket.zendesk.com/attachments/token/MIBVowJdmnNeL5Fp1dVg5E5O1/?name=OBSJVA04.PNG
   [2]: https://j5createticket.zendesk.com/attachments/token/gHSEPkYtPQ8cWo3BpE5P9l734/?name=OBS2.png
   [3]: https://j5createticket.zendesk.com/attachments/token/aIUkdXtOnryevx5usVSoSPobm/?name=OBS3.PNG
   [4]: https://j5createticket.zendesk.com/attachments/token/dT4BOaHrX5nGGUlpq4Dd0BY3s/?name=OBS4.PNG
   [5]: https://j5createticket.zendesk.com/attachments/token/DpubzserMJdR5d7eJnKjVHWW2/?name=OBS4a.PNG
   [6]: https://j5createticket.zendesk.com/attachments/token/7adh17fAJU2WIOIXqf0WRWLIH/?name=OBSJVA04-5.png

