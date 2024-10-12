### Importing Coordinates

To import coordinates of an object or view from stellarium you must first enable remote control.

* Open stellarium and select the configuration window on the left hand edge.
 
![Screenshot 2024-10-12 193657](https://github.com/user-attachments/assets/0a246c32-1eb3-4464-8ccd-d039a3e18e07)

* Scroll down to and select remote control, select "Load at Startup" then restart Stellarium.

![Screenshot 2024-10-12 193746](https://github.com/user-attachments/assets/cbbd2a29-3394-4c4d-8920-fba28e2a3896)

* Once again open the configuration window and scroll down to "Load at Startup" and click Configure.
* In the new window, select "Server enabled" and "Enable automatically on startup", also make a note of the port (usually 8090) or change the port to one that fits your preferred setup.

![Screenshot 2024-10-12 193802](https://github.com/user-attachments/assets/f0c3e44f-066c-42ad-ad9c-6b8b2af439a5)

* Restart Stellarium to be sure everything is loaded correctly.

* You can check all is working correctly by selecting an item in stellarium and then Alt-Tabbing (or using the non-fullscreen button
![Screenshot 2024-10-12 200731](https://github.com/user-attachments/assets/3767e05d-be80-4788-bd9f-33fa5b450d18)) out to a web browser and entering the following URL, you should receive a JSON reply detailing the object you selected. [http://localhost:8090/api/objects/info?format=json](http://localhost:8090/api/objects/info?format=json)


Once Stellarium is confirmed to be working correctly you can proceed to setting up SSC/Alp.

In the SSC Config section enter the IP address of the machine running Stellarium in ST Host, and the port you noted / entered earlier in ST Port and click save at the bottom of the page.

Retrieving coordinates is as simple as selecting an item or moving the camera view to an area in Stellarium and then clicking the retreive button in SSC.

![Screenshot 2024-10-12 201653](https://github.com/user-attachments/assets/c6fbcd56-0567-489c-a520-0589bba2726d)


