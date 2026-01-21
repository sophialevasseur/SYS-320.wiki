## Setting Up Google Remote Desktop
* On the Ubuntu VM, open up Google Chrome and log in
* Search https://remotedesktop.google.com/headless and download the .deb file

***

<img width="1705" height="808" alt="image" src="https://github.com/user-attachments/assets/c3ed8d2b-323e-490e-b340-4581bbba8c24" />

***

* Open up a command line interface and type `sudo apt-get update`
* To install the remote desktop installation file type the command `sudo apt install ./chrome-remote-desktop_current_amd64.deb`

***

<img width="1521" height="385" alt="image" src="https://github.com/user-attachments/assets/31b50101-de07-4645-8c6d-51a2c1c08568" />

***

* Click Authorize on Chrome Remote Desktop
* After you click authorize, you will see a few options for commands to run in cmd. Run the command with that has display as its first action: 

***
 
<img width="775" height="69" alt="{D11D9BC6-D617-4DD7-BEB2-7B1EEC9B6B00}" src="https://github.com/user-attachments/assets/6f7d0981-b055-4bff-80bb-2bf8cea5fbac" />

***

* Enter a 6 digit pin you will remember
* You should now see the Xubuntu remote desktop as shown below

***
<img width="1685" height="590" alt="image" src="https://github.com/user-attachments/assets/e836e3c4-2ba8-4e35-adf2-38843442107d" />

***

## Set up on Windows VM
* Follow similar steps you did for Xubuntu VM, except do not set up using SSH
* Ensure you have the remote desktop extension downloaded or it will NOT work
