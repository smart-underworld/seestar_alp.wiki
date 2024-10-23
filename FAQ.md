This is the FAQ page

# Support Resources

I will set priority on responding from my Github and my Discord Channel:

Public Discord Channel for up to date info https://discord.gg/B3zDCAMP4V

Facebook Group: Smart Telescope Underworld https://www.facebook.com/groups/373417055173095/

YouTube Channel https://www.youtube.com/channel/UCASdbiZUKFGf6VR4H_mijxA

Github https://github.com/smart-underworld

# Using Seestar_alp and the Seestar App together

When the Seestar is powered up Seestar_alp should always be the first thing that connects to it. This ensures that Seestar_alp is treated as the Master device and can send commands to the S50.  After initialization you can also connect with the normal Seestar App from mobile phone/tablet e.g. to view live images. 

If you connect in the wrong order i.e. App first then Seestar_alp will probably fail to send commands because it will be in Guest mode on the S50. If the App has connected then it may stay running in the background on the mobile device and need to to forced stop from App settings.

Note: this behaviour by the ZWO firmware is a developing change and may be different when the Mosaic Beta firmware is released.

# Raspberry Pi supported Operating Systems

On a Raspberry Pi you need to install a 64-bit OS - either Bookworm Lite version or with the Desktop GUI.   32-bit OS is not supported.

Generally it is a good idea to keep the OS up to date with patches. On the Desktop version this can be done using this icon when updates are available  
![image](https://github.com/user-attachments/assets/998b48e0-cc88-42ed-a574-2f4c382f5dd5)

# How to force an update on Raspberry Pi

On a Pi seestar_alp is usally updated simply by running the update.sh script in the raspberry_pi folder.  However, sometimes on major updates the script itself needs to be updated before you run it (e.g. you may receive errors during the update).  In this case use the following commands

`cd ~/seestar_alp`  
`git pull`  
`./raspberry_pi/update.sh --force`  



