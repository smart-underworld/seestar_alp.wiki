WORK IN PROGRERSS  
Written for v2.2.2  2024-10-23  
Note: SSC is developing rapidly so the screenshots here may not exactly match later versions.

This Wiki page gives a short description of each of the SSC webpages with typical screenshots. It is not designed to list every single thing but to allow people an overview especially if they do not yet have SSC running.

## MENU BAR  
The menu bar appears on all SSC pages. The drop down on the right hand side is important to understand, it shows each of the Seestars you have configured. Selecting one Seestar here will then make whatever page you are on apply to that Seestar. At the bottom of the list is SeeStar Federation, this will make the page apply to all the Seestars that are connected.

![image](https://github.com/user-attachments/assets/b7abf579-ff71-4b41-abb1-59134e8e6b1f)

At the bottom of every page the version information for SSC is shown  
![image](https://github.com/user-attachments/assets/8a2d3861-aed7-4e9a-8d3e-0c53ab56c4de)

## HOME  
The Home page shows basic information about which Seestars are connected one after another. If none are connected it will tell you that SSC is in offline mode.
![image](https://github.com/user-attachments/assets/fec3ee82-76b4-44b8-a3bf-b302aa543aec)

## COMMANDS  
The top section shows the status of the key activities for each Seestar e.g. AutoFocus, Stacking, FilterWheel etc. Green background is a normal state, Red background indicates an error.  
![image](https://github.com/user-attachments/assets/24008d09-ecef-4a67-9326-acd392e57b34)

The lower section allows you to select a wide range of commands from the dropdown lists to send to the Seestar (remember as shown above if you have selected Seestar Federation then the commands will be sent to all the Seestars). The Start-Up Sequence section is designed to send all the commands necessary after powering up your Seestar - it is particularly designed to initialize and align EQ mounted scopes but also works for Alt/Az ones.  
The Output box will show the status/information returned from the scope, this varieis widely according to the particular command.  
![image](https://github.com/user-attachments/assets/eea146eb-38e8-40a5-9b73-7b13853c97da)  

## GOTO
This will send the Seestar to a particular object. You can search by object name (internet connection will be required) or select coordinates from the Clipboard, Stellarium or an existing Seestar FITs file.  
![image](https://github.com/user-attachments/assets/b53063ef-3691-47bc-bbdd-b58b6ebee781)

## IMAGE  
The first part of this page is the same as for the GOTO page but the second part adds exposure settings so that the Seestar will start imaging. Other imaging options can be set e.g. Gain, Filter and auto focus.  
![image](https://github.com/user-attachments/assets/0a6a2077-d0cb-4103-b07c-7872dde21e55)

## LIVE
The Live view page is an experimental feature and will be documented when it is released for general use in SSC

## MOSAIC  
Again much of this page is similar to the boxes on the Goto and Imaging pages but in addition you can specify the number of mosaic panels in RA and Dec in order to form a series of images which can be made into a mosaic using additional software.  The Mosaic feature works best on EQ mounted scopes, with Alt/Az the results will vary somewhat due to field rotation and you should generally select at least 40% panel overlap to avoid gaps between panels.  
Note: For advanced use you can select to image particular panels in the series.  
![image](https://github.com/user-attachments/assets/2a259964-c5ea-4a23-8120-e24763f4f73d)

## PLANNING
A very feature rich page allowing observing sessions to be planned - requires internet access for most features
AstroMosaic - Search by object name and see an image of that object, set grid size in order to plan a mosaic (panels shown are for EQ mounted scope) and send the selected mosaic to the scheduler. _Tip: use the mouse wheel to zoom in and out of the panel display._  
![image](https://github.com/user-attachments/assets/2ac98116-5df8-4951-9bf7-d80820136bec)

Graphs show the visibility of the object for this night and for the year ahead.
![image](https://github.com/user-attachments/assets/e41441c3-486b-4455-9711-174739dc92ee)

Twilight Times and Clear Outside forecast can also be seen  
![image](https://github.com/user-attachments/assets/14e759e4-e1f4-43ab-8462-cb00745e11a9)

## SCHEDULE
The heart of SSC automated observing is the Schedule page. Here the user can combine a number of activities and make a whole night of automated observations. The top part shows the Schedule activities (future developments will allow the schedule to be edited). There are options to import/export schedules.
From the lower part select the items you want, configure them then submit to the schedule. Available options are :-
* Wait Until
* Wait For
* Auto Focus
* Image
* Mosaic
* Shutdown
* LP Filter
* Dew Heater

When ready click Start to begin the schedule.  
![image](https://github.com/user-attachments/assets/673075fc-354b-4af1-b649-fb037e13a51e)

By combining the various elements a whole night of imaging can be scheduled e.g.  
![image](https://github.com/user-attachments/assets/19085632-c8bf-45ac-8626-5b1c52a5b37f)


## SETTINGS
Displays and controls many options of the Seestar - some will be familiar from the Seestar App but SSc allows you to control others which are not in the App.  
![image](https://github.com/user-attachments/assets/d8bf7c5d-2705-4897-bbe8-06f3ac65a467)

## SSC Config
Configure the SSC from here - there is a [separate wiki page for configuration](https://github.com/smart-underworld/seestar_alp/wiki/SSC-configuration)   

## Stats
Displays various statistics about the selected Seestar (some of this information is also shown on the Home page)  
![image](https://github.com/user-attachments/assets/5c8bd6f2-ce87-4091-88e3-33d4e09589ca)

## Support
This pages allows you to help the developers when reporting a bug by collecting together a bundle of information  
![image](https://github.com/user-attachments/assets/5f1794d1-044a-4408-ab1e-45e9b173ff56)









