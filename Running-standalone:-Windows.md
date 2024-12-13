# Installation
The easiest way to install and run on Windows is to download a zip file that will allow you to run from one .exe file and everything will come up. If you want to run from source code then you will need to follow the Mac/Source install below.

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

# Updating from prior version
Rename the directory that you are currently using for the code and download and install the new version.  This give you a way to revert to the old version if there is an issue.  You will need to make any changes to your config.toml in the new version.