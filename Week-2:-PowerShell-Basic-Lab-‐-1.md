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

* 3 - 3 - Show me what classes there is of Win32 library that starts with net
> Get-WmiObject -___ | Where-Object { ___ -ilike "Win32_ ___" } | ___
> Get-WmiObject -List | Where-Object {$_.Name -like "Win32_Net*"} | Sort-Object Name | Select-Object Name

***



***

* 4 - Sort alphabetically
> 

***



***






