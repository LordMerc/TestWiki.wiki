# Windows: No Internet/IP Release/FlushDNS

I am sorry to hear you are experiencing issues with your Ethernet connection! If you are receiving errors with your connection such as "No internet connection" or "Invalid IP address" please try the following steps with the device fully connected.

1. Hold down the Windows Key + R to open a run box.

2. In the run box type "cmd" then click OK, this will open your command prompt.

3. In the command prompt type the following commands in the provided order. Please ensure that the commands run in full. You will be prompted to type again once a command has finished running. (please note you will loose any internet connection during this process.  


  1. ipconfig /release
  2. ipconfig /flushdns
  3. ipconfig /renew
  4. ipconfig /registerdns
  5. After running the above commands you should now be showing a network connection.

Please let us know if you require any additional assistance or are experiencing any further issues.

Thank you,
