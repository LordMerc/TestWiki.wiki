# Windows: Get Crash/Dump File

Can you send us the complete dump file for your Windows computer?

So that we may be able to determine why Windows encountered a BSOD, we will need to enable the Complete memory dump option in Windows. This information will provide strictly hardware and software environments (no personal data) and will help us to potentially determine the root cause of the current issue.  
  
To start, you need to define the memory restrictions for the dump file. In order to do so, perform the following actions:

1. Open the Run command box. (This can be done by simultaneously pressing: Windows Key + R)

2. Within the Run command box type: **msconfig **,then press enter.

3. Click the "**Boot**" tab

4. Click "**Advanced options...**"

4. Check "**Maximum memory**" and specify "**2048**" for the value

5. Click the "**OK**" button

6. Click the "**OK**" button to close the window

7. Click the "Restart" button to apply the changes.

*Before restarting your system, save all open files and close all running applications.

In order to get the complete memory dump file, perform the following actions:

1. Open the Run command box. (This can be done by simultaneously pressing: Windows Key + R)

2. Within the Run command box type: **control sysdm.cpl,,3 **,then press enter.

3. In the "System Properties" window, click on the "**Advanced**" tab

4. Under the "**Startup and Recovery**" section, click the "**Settings...**" button

5. Under "**Write debugging information**" section, select "**Complete memory dump**" from the drop-down menu.

6. Click the **OK** button

7. Restart the computer.

After you have completed saving the MEMORY.DMP file, please ensure that you reset the max memory value back to default, as this will reduce your computer's usable RAM that of 2048 MB.  
Reducing the max memory value will help reduce the size of the MEMORY.DMP file while also making it more accurate by only having core service running, as we want as little running in the back ground as possible.

In order to locate the dump file and send it to us:

1. Open the Run command box. (This can be done by simultaneously pressing: Windows Key + R)

2. Within the Run command box type: **%SystemRoot%** ,then press enter.

3. From this directory, locate the file titled "**MEMORY.DMP"**

4. Click [**HERE**][1] to upload this file to the following Google Drive Form.  
  
Thank you,

   [1]: https://docs.google.com/forms/d/1Mv6XH8MsB4ryIBnzUsLiR7Uir_J5Q6xQv58q11zMLdQ/edit?usp=sharing

