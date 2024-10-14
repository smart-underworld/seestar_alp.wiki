### Importing Coordinates

To import coordinates of an object or view from stellarium you must first enable remote control.

* Open Stellarium and select the Configuration window on the left hand edge.
 
![Screenshot 2024-10-12 193657](https://github.com/user-attachments/assets/0a246c32-1eb3-4464-8ccd-d039a3e18e07)

* Choose "Plugins" tab
* Scroll down in the left selection window to "Remote Control" 
* Tick "Load at Startup" in the "Options" at the bottom
* Choose "Main" tab
* Click "Save settings" then restart Stellarium.

![Screenshot 2024-10-12 193746](https://github.com/user-attachments/assets/cbbd2a29-3394-4c4d-8920-fba28e2a3896)

* Once again open the configuration window 
* Goto "Plugins / Remote Control" 
* Scroll down to "Options" and click Configure.
* In the new window, select "Server enabled" and "Enable automatically on startup", also make a note of the port (usually 8090) or change the port to one that fits your preferred setup.
* Click "Save settings"

![Screenshot 2024-10-12 193802](https://github.com/user-attachments/assets/f0c3e44f-066c-42ad-ad9c-6b8b2af439a5)

* Restart Stellarium to be sure everything is loaded correctly.

* You can check all is working correctly by selecting an item in stellarium and then Alt-Tabbing (or using the non-fullscreen button
![Screenshot 2024-10-12 200731](https://github.com/user-attachments/assets/3767e05d-be80-4788-bd9f-33fa5b450d18)) out to a web browser and entering the following URL, you should receive a JSON reply detailing the object you selected. [http://localhost:8090/api/objects/info?format=json](http://localhost:8090/api/objects/info?format=json)


Once Stellarium is confirmed to be working correctly you can proceed to setting up SSC/Alp.

In the SSC Config section enter the IP address of the machine running Stellarium in ST Host, and the port you noted / entered earlier in ST Port and click save at the bottom of the page.

Retrieving coordinates is as simple as selecting an item or moving the camera view to an area in Stellarium and then clicking the retreive button in SSC.

![Screenshot 2024-10-12 201653](https://github.com/user-attachments/assets/c6fbcd56-0567-489c-a520-0589bba2726d)

***

### Controlling Seestar from Stellarium
Seestar can be controlled via Stellarium using the steps in /docker/README.md as a guide.  Running on Linux Mint/Ubuntu ("jammy") and using Stellarium-24.1-qt5-x86_64.AppImage :

```
mkfifo /tmp/seestar

#assuming indi stuff is already installed ...
indiserver -f /tmp/seestar &

#install pyindi : #note that this is different than PyIndi and this
# particular fork of the MMTObservatory source is more up-to-date
pip install git+https://github.com/stefano-sartor/pyINDI.git

#The expected location of a .dtd file appears to be under /device
#The simplest approach for me (mconsidine) was to create a symlink where
#  it is expected to be, pointing to where it is (which is a level higher)
#So, in the system's site-packages/pyindi/device folder make a symlink via ln -s ../data data
~/.local/lib/python3.10/site-packages/pyindi/device$ ln -s ../data data

#in seestar_alp/indi folder :
#edit or copy and edit this .py script to correctly point to the files mentioned. Then run it ...
python3 start_indi_devices.py

#in seestar_alp/ continue as usual
python3 root_app.py
```
Once that is done (from README.md noted above):
- In Stellarium, enable the Telescope Control plugin by clicking Load on startup  

- Restart Stellarium, go to the Telescope Control plugin and click Configure  

- Click Add New Telescope icon  

- Click INDI/INDIGO  

- Name the telescope Seestar (or whatever else you'd prefer)  

- Select Equinox of the date (JNow) 

- Leave INDI host settings at defaults and click Refresh Devices

- You should see "Seestar Alpha" (or whatever you called it in your config.toml file) listed

- Click OK and then Connect

- You should now see the location of your Seestar on the Stellarium sky atlas. Its position
will update every couple of seconds.

If you click on an object and then access the telescope control, you can select "current object" and "slew"

![image](https://github.com/user-attachments/assets/e37b3cfc-9be5-49b1-953b-1efaa7d1d0b6)

![image](https://github.com/user-attachments/assets/d8ddc511-ab90-4d8f-a826-1103fef06adf)


