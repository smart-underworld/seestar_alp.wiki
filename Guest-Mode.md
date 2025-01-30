# Intro
Beginning with the 2.1.0 app / 3.31 firmware, ZWO introduced the concept of a "master" controller, and "guest" connections that can observe, but not control the device.

# Getting SeeStar app to release control
SSC must be the master in order to control the SeeStar S50.

If launched first, it will claim control.

If the SeeStar app is launched first, SSC will enter Guest mode, and most functions will be restricted.

To get the SeeStar app to release control, go to:

Advanced Settings -> Demonstration Mode

<img alt="demo mode" src="https://github.com/user-attachments/assets/a7a0a5a4-6356-483a-af9f-fb0640811f6b" width="20%" />

If Guest mode is enabled, press the small info icon (i) next to the text - then press the "Release control" button 

<img alt="SeeStar Release control" src="https://github.com/user-attachments/assets/1dd62654-6843-4e81-ae50-8f5a8acac93c" width="20%" />

# Claiming / Releasing control with SSC Control page

SSC will claim control if launched first if no client has grabbed control.

To explicitly claim, or release control - this can be done in the SSC's command page, under Startup/Shutdown commands.

<img width="281" alt="SSC Release control" src="https://github.com/user-attachments/assets/19de95a3-5cee-4318-8afe-18b448adab41">

*Note* that you must release control from whatever client has it before you can claim control from SSC.

You can now disable guest mode. Doing so will make your life easier, unless you're worried about other people trying to grab control of your scope.

# Home / Stats page

Whether ALP has control, and the connected clients can be seen on this page


<img width="603" alt="Screenshot 2024-11-30 at 9 06 45 PM" src="https://github.com/user-attachments/assets/847d6a41-1e25-4b05-a191-01ff615c2a39">

# Guest mode page

As of v2.3.4, SSC has a "Guest Mode" page, to indicate what clients are connected to the scope, and who has control.

An example video is below, showing ALP running on a Mac, a Raspberry Pi, and the SeeStar app on an iPhone.
Control is released, then gained again


https://github.com/user-attachments/assets/d7c357f1-e224-4b95-886e-ab65dfea05e0

