You can access the logs of the system from both the Web and the Serial Terminal.

# Web Logs

To access the web logs, press the "Log" button on the Web UI. This will show you the logs of the system.

Here is an example of what the logs look like:

![image](https://github.com/wolfen351/public-micropython-iot-platform/assets/5477547/311de752-560a-43dc-b9a7-2d3ee4b141df)


# Serial Logs

To access the logs via Serial (USB), you can use a terminal program such as [PuTTY](https://www.putty.org/) or [Tera Term](https://ttssh2.osdn.jp/index.html.en). 

The powershell module also includes a simple script to access the logs via Serial. You can use the following command to access the logs:

```powershell
Install-Module serial-toys.psm1
Show-SerialLog
```