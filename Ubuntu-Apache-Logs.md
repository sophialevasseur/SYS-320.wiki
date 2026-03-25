# Creating Ubuntu Apache Logs:
1. Start your Ubuntu VM

2. Start your terminal 

3. Update your Ubuntu install utility, type and enter:
    * `sudo apt-get update`

***
<img width="519" height="201" alt="image" src="https://github.com/user-attachments/assets/9678b683-7edf-4f22-a1fe-14ef5147428f" />

***

4. Install apache2, type and enter:
    * `sudo apt-get install apache2`

***
<img width="465" height="290" alt="image" src="https://github.com/user-attachments/assets/de6b4380-fa9a-482f-b8a8-3ff5d7036d02" />

***

5. Start apache2 as a service, type and enter:
    * `service apache2 start`

    * `service apache2 status`

***
<img width="661" height="295" alt="image" src="https://github.com/user-attachments/assets/5a177897-8a83-4aae-82fb-58514a10fcb8" />

***

6. Get your IP address and take a note of it. Type and enter:
    * `ip addr`

***
<img width="721" height="241" alt="image" src="https://github.com/user-attachments/assets/541b6e89-9f40-4710-b300-6af2ccdddcb9" />

***

7. Open a web browser and access your IP address to verify your connection. You should see Default Apache2 Page.
    * Search: http://10.0.17.26

***
<img width="896" height="517" alt="image" src="https://github.com/user-attachments/assets/6058ecc9-8ebf-4fa0-8edf-a2793bb59d46" />

***

8. Let's create a few pages. Remove the default index.html in /var/www/html and create your own index.html with the following content:
    * If there is content from the apache index page you can select all and delete with the following commands:
      * Go to the beginning of the file: **Alt + \**
      * Set the mark: **Ctrl + 6**
      * Go to the end of the file: **Alt + \** OR arrow down using keys!
      * Delete the selected text: **Ctrl + K**

***
<img width="461" height="296" alt="image" src="https://github.com/user-attachments/assets/4ac0dc97-dd84-41fd-8aa6-1c718e300c89" />

***











