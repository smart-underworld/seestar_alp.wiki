## **You can check out the video tutorial for this [HERE](https://www.youtube.com/watch?v=KipyTFPds00)**

## **If interested in installing from source code and always staying up date, you can find a tutorial [HERE](https://youtu.be/uChvSCBejy0)**

# Step 1 - Prepare

## Installation
The easiest way to install and run on Windows is to download a zip file that will allow you to run from one .exe file and everything will come up.

**BEFORE** downloading, ensure you understand how your anti-virus application works. Some users have reported their anti-virus application blocking the download.
* You can find some troubleshooting links to specific anti-viruses at the bottom of this page.

Download win_seestar_alp.zip from the lastest release at [this github location](https://github.com/smart-underworld/seestar_alp/releases)

Releases will be named with the version of the seestar_alp code. Eg:

`v2.1.1`

or

`v2.1.1-51-gdb0d6cc`

NOTE that the simpler of the two, without the `-51-gdb0d6cc` is an official release, and the other one is a build done in-between official releases. Know that these may not be as stable.

Unzip the file and put the enclosed folder anywhere you would like.
Open a command window and navigate the the folder that contains seestar_alp.exe
Now execute seestar.exe, you should see the message "Startup Complete" when everything is ready to go.
If the Seestar is not turned on you will see messages in this command windows.

The web interface should be available in your browser at <http://localhost:5432/>.

If you need to modify the config.toml file it is located in the _internal subdirectory.
Log files named alpaca.log will be written to the same directory as the executable
Ctrl-c will close the windows when you are finished

## Updating from prior version
Rename the directory that you are currently using for the code and download and install the new version.  This give you a way to revert to the old version if there is an issue.  You will need to make any changes to your config.toml in the new version.

***

# Step 2 - Download
* On the [releases](https://github.com/smart-underworld/seestar_alp/releases) page, the most current version will be on top.<br>
* You will see > Assets, clicking this will display the versions available for download.<br>
* For Windows, you will need to download the win_seestar_alp.zip.<br>
* Your download will begin. Ensure it does not get blocked by your browser or anti-virus.

***

# Step 3 - Extract
* Since the file is in .zip format, you will need to extract it before we can use the application.<br>
* The default download location in Windows will be the Downloads folder. You will find the win_seestar_alp.zip there, unless you specified elsewhere.<br>
* Right click on the win_seestar_alp.zip and select Extract All from the menu.<br>
* Choose where you would like to extract the files. I typically leave this on the Default settings and just click Extract.<br>
* If you left the default settings, your win_seestar_alp folder will appear in the Downloads folder now without the .zip extension.

***

# Step 4 - Set-up
* Verify your new extracted folder contains a folder labeled "_internal" and a file labeled "seestar_alp". If you do not see these, it is likely your anti-virus has blocked and removed them. Refer to the bottom of this page for anti-virus specific links to help troubleshoot.<br>
* Double click on the seestar_alp.exe to run for the first time.
* A terminal screen will pop up. Wait until you see **Startup Complete** before moving on. **DO NOT CLOSE THIS WINDOW**<br>
* This terminal window is what runs the application for you so you can access it via a web browser. So just minimize it and don't close it.<br>
* Open a browser and navigate to http://localhost:5432/

***

# Step 5 - Connecting to your Seestar S50
## Option 1 - Direct Connect
* Connect to your Seestar WiFi SSID and reload your browser page of http://localhost:5432/. You will now be at the SSC home page.
## Option 2 - Station Mode
* You can connect your Seestar to a WiFi network to be able to access it via the app on any phone or tablet connected to the same network.<br>
* Click on the WiFi name to enter the settings. You will see an option to turn on station mode. Once you have turned this on, connect it to whatever network you would like.<br>
* Once it's connected to your WiFi, you may get disconnected from the Seestar in the app. Make sure your phone/tablet is on the same network you just connected your Seestar to and it will automatically connect to your Seestar.<br>
* You can refer to the guide from ZWO for image references [here.](https://h5.seestar.com/course/4664)

***

# Step 6 - Start Using SSC!
* To get familiar with SCC and all of its functions, proceed to the [Basic User Guide](https://github.com/smart-underworld/seestar_alp/wiki/SSC-Basic-User-Guide).

***

# Anti-virus Troubleshooting
### The links below are from the official support pages of the anti-virus listed that will instruct you how to add exclusions.
* [Windows Security](https://support.microsoft.com/en-us/windows/add-an-exclusion-to-windows-security-811816c0-4dfd-af4a-47e4-c301afe13b26)
* [Norton](https://support.norton.com/sp/en/us/home/current/solutions/v3672136)
* [AVG](https://support.avg.com/SupportArticleView?l=en&urlName=avg-antivirus-scan-exclusions&q=exclusion&supportType=home)
* [McAfee](https://www.mcafee.com/support/s/article/000001661?language=en_US&msockid=20e9d819ee466a653ec9ccb2ef116b36)
* [Bitdefender](https://www.bitdefender.com/consumer/support/answer/2393/#:~:text=Follow%20the%20steps%20below%20to%20add%20an%20exception,switch%20next%20to%20Advanced%20Threat%20Defense.%20More%20items)
* [Avira](https://www.avira.com/en/blog/exceptions-avira-antivirus-3-steps#:~:text=Select%20PC%20Protection%20%3E%20Real-Time%20Protection%20%3E%20Exceptions.,the%20changes.%20The%20configuration%20menu%20will%20be%20closed.)