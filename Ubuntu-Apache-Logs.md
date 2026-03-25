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

  * Create page1.html & page2.html with the following content:

***
<img width="401" height="283" alt="image" src="https://github.com/user-attachments/assets/9bd757f5-ba0b-444f-93b7-941b233b5688" />

***
<img width="449" height="279" alt="image" src="https://github.com/user-attachments/assets/86359e7e-61fc-441a-82d7-7f7efa131ed8" />

***

9. Browse through your pages from your web browser by clicking on the links a few times (this will create logs):

***
<img width="415" height="224" alt="image" src="https://github.com/user-attachments/assets/e7c93b10-a8ef-4b20-9326-ede7ec27d6ce" />

***

10. Let's install curl
    * `sudo apt-get install curl`

***
<img width="557" height="358" alt="image" src="https://github.com/user-attachments/assets/00a4b8d2-5a44-4f33-b808-e0c4458b5aef" />

***

11. Access to your web page using curl:

***
<img width="375" height="257" alt="image" src="https://github.com/user-attachments/assets/5ae4ceea-7af2-4204-8c20-20046ee1726c" />

***

12. Lets create a script called basic_access_intruder.bash that will access to the web page 20 times in a row:
    * Create the basic_access_intruder.bash file in week11 directory of your working directory
      a. It will have a for loop that will execute 20 times.

      b. In your for loop, call curl (from the screenshot above but with your ip address)

    * Deliverable-2: Share screenshot of the contents of your basic_access_intruder.bash and screenshot of it running like one below:

***
<img width="438" height="297" alt="image" src="https://github.com/user-attachments/assets/3b506a9c-0c54-4e73-9bc3-e0de3bc75240" />

***
<img width="490" height="244" alt="image" src="https://github.com/user-attachments/assets/4a64a23f-21e6-4d6e-88de-b1fda7f89bef" />

***

# Accessing Ubuntu Apache Logs:
1. Your Apache logs will be under /var/log/apache2/

***
<img width="422" height="103" alt="image" src="https://github.com/user-attachments/assets/e3c0b9de-df89-4191-a571-02692eb94abf" />

***

2. You can use cat, tail, head and similar terminal commands to obtain the contents of a file

***

***

3. You can use grep, awk and similar commands to filter the contents of a file

***

***

* Deliverable 3:  Utilizing a series of pipes (using "|") with cut, grep, and trim to display only IP address and page name, for records that indicate access to page2.html. Share a screenshot of the contents of your bash file and a screenshot of your script running the one below (but for page2.html):

***
<img width="450" height="197" alt="image" src="https://github.com/user-attachments/assets/09a42f90-cb8b-4f7a-849e-06ea26fd015d" />

***

# Function Processing Ubuntu Apache Logs: 

* Deliverable-4: Create a function that is called pageCount. This function will return how many times each page was accessed. Share a screenshot of your script. Share a screenshot of your script running like the one below:


***
<img width="439" height="386" alt="image" src="https://github.com/user-attachments/assets/3ee978e5-045e-4ed9-85f2-ab7664fde9d0" />

***

