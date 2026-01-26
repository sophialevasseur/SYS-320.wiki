# Lab Tasks: 
* Objective: Complete the commands to obtain the results given
*  Deliverables: Take screenshot for every command returning the results as intended (showing full command)

# Part-1 Networking

***

* 1 - Get IPv4 Address from Ethernet Interface
> `(Get-NetIPAddress -AddressFamily IPv4).IPAddress`

***

<img width="637" height="226" alt="image" src="https://github.com/user-attachments/assets/3d452206-471b-4910-b3ec-6178c7837538" />

***

* 2 - Get IPv4 PrefixLength from Ethernet Interface
> `(Get-NetIPAddress -AddressFamily IPv4).PrefixLength`

***

<img width="738" height="135" alt="image" src="https://github.com/user-attachments/assets/edff4fd9-fd8a-4824-80bc-c55c391f186c" />

***

* 3 - Show me what classes there is of Win32 library that starts with net
* 4 - Sort Alphabetically
> `Get-WmiObject -List | Where-Object { $_.Name -like "Win32_Net*" } | Sort-Object Name | Select-Object Name`

***

<img width="701" height="314" alt="image" src="https://github.com/user-attachments/assets/d19b5223-30ed-407b-897f-4da91d2a096e" />


***

* 5 - Get DHCP Server IP 
> `Get-CimInstance Win32_NetworkAdapterConfiguration -Filter "DHCPEnabled=True" | Select-Object DHCPServer`


***

<img width="713" height="268" alt="image" src="https://github.com/user-attachments/assets/54f535c1-3706-41a3-a1e7-e6b57671143c" />

***

* 6 - Hide the table headers
> `Get-CimInstance Win32_NetworkAdapterConfiguration -Filter "DHCPEnabled=True" | Select-Object DHCPServer | Format-Table -HideTableHeaders`

***

<img width="867" height="184" alt="image" src="https://github.com/user-attachments/assets/48f99760-3366-4e66-a822-812f85da1618" />

***

* 7 - Get DNS Server IPs for Ethernet interface and only display the first one
> `(Get-DnsClientServerAddress -InterfaceAlias "Ethernet" -AddressFamily IPv4).ServerAddresses[0]`

***

<img width="639" height="146" alt="image" src="https://github.com/user-attachments/assets/249f7be8-9249-48d2-a0dd-82e301b683a5" />

***


# Part 2: Directory Listings

***

* 8 - List all the files in your working directory

***

<img width="433" height="128" alt="image" src="https://github.com/user-attachments/assets/df7c12ba-ee33-47b9-afde-7e5776981b13" />

***

* 9 - Create a folder called "outfolder" if it does not already exists

***

<img width="326" height="118" alt="image" src="https://github.com/user-attachments/assets/50e8228b-c366-4740-b1d9-fcbbf3d0a448" />

***

* 10 - List all the files in your working directory

***

<img width="623" height="477" alt="image" src="https://github.com/user-attachments/assets/3829458e-7c18-423b-9430-b318a4aacad1" />

***

<img width="688" height="458" alt="image" src="https://github.com/user-attachments/assets/cd1d5066-db5f-414c-a50d-9d644e98a0ab" />

***

* 11 - Without changing the directory (do your operations recursively without getting into the child directory), find every .csv file and change their extensions to .log. Then,**** recursively display all the files 

***

<img width="303" height="281" alt="image" src="https://github.com/user-attachments/assets/4aeab810-ccfe-47eb-9f0e-8fd05f13d3d3" />

***

<img width="1075" height="348" alt="image" src="https://github.com/user-attachments/assets/2e655bb4-d9f3-4fbf-af93-a43d60e56975" />

***