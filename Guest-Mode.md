# Intro
Beginning with the 2.1.0 app / 3.31 firmware, ZWO introduced the concept of a "master" controller, and "guest" connections that can observe, but not control the device.

# Getting SeeStar app to release control
SSC must be the master in order to control the SeeStar S50.

If launched first, it will claim control.

If the SeeStar app is launched first, SSC will enter Guest mode, and most functions will be restricted.

To get the SeeStar app to release control, go to:

Advanced Settings -> Guest Mode -> Release Control
![IMG_6642](https://github.com/user-attachments/assets/1dd62654-6843-4e81-ae50-8f5a8acac93c)



