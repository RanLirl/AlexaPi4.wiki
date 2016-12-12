Welcome to the AlexaPi4 wiki!
***


**1.Project Objective**  

The objective of this project is that the Alexa Voice Service (AVS) allows you to integrate Alexa’s built-in voice capabilities into your connected products. With AVS, the user is able to ask questions, such as weather, news, transportation, etc. It can even do other unique things such as play music for the user. 
***


**2.Components**

* A Raspberry Pi
* A Computer/ Laptop
* An SD Card
* A Speaker
* A Microphone
* A button connected between GPIO 18 and GND
* The USB Cable

Download Link
Putty: http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html
***


**3.Setup Procedures**

**Step One: Register for an Amazon Developer Account**

First, you must create a free developer account at developer.amazon.com. 

1.Log into your Amazon Developer Account.

2.Click on the Alexa.

3.Click Register a Product Type of Device.

4.Name your device type and display name (You can chose “Raspberry Pi” for both).

5.Click Next.

6.On the Security Profile screen, click “Create new profile.”

7.Under the General tab, (next to “Security Profile Name”) name your profile. Do the same thing for the description. Click Next.

8.Make a note of the Product ID, Client ID, and Client Secret that the site generates for you.

9.Click the Web Settings tab, then click the Edit button next to the profile dropdown.

10.Next to Allowed Origins, click, “Add Another” and type in: http://localhost:5000.
 
11.Next to Allowed Return URLs, click “Add Another” and type in: http://localhost:5000/code, Click Next.

12.The Device Details tab is next. Just choose other as category, and write few words in the description. Then, choose “longer than 4 months/TBD”, and 0”0” of the last one. Click Next.

13.Finally, you can choose “No” in the Amazon Music. Click Save.
***


**Step Two: Clone**
 
1.Open the Terminal application on the Raspberry Pi and type: cd Desktop and press Enter.

2.Type in git clone https://github.com/sammachin/AlexaPi.git, and press Enter.

3. Type “cd AlexaPi”.
***


**Step Three: Install Alexa**

1.Firstly, you should log in using a new terminal window. The login name is “pi”, and the password is “raspberry”.

2.Type “sudo ./setup.sh”, and also type “y”.

3.Then, you need to type the Product ID that you can find it on the security profile of your amazon developer account.

4.Copy and paste the Description.

5.Copy and paste the Profile ID.

6.Copy and paste the Client ID.

7.Copy and paste the Client Secret.

8.Type your IP address in a new browser and hit continue. This will allow the Alexa Service into your raspberry pi.

9.Type “sudo nano creds.py”, and go to last one enter “refresh token+=”. Also, put a quote of the following code.

10.For test it, type “ python main.py”
***


**Step Four: Automatically Start**

If you want your raspberry Pi to start AlexaPi automatically, you should finish the following steps.
1.Type “nano alexa.sh”.

2.Type “result=`ps aux | grep -i "main.py" | grep -v "grep" | wc -l`if [ $result -lt 1 ] then
sudo python /home/pi/AlexaPi/main.py & fi”

3.Type “crontab –e”.

4.Type “* * * * * sh /home/pi/alexa.sh”.
***


**Step Five: Talk to Alexa**

After doing all the steps, you can talk to your raspberry pi. You can ask general questions that can be found on the internet such as weather, time, etc. By using Alexa, you can do fun and interesting things like have Alexa sing you a song or make a joke.
***


**4.Summary**

In general, the objective is that the Alexa Voice Service (AVS) allows you to integrate Alexa’s built-in voice capabilities into the Raspberry Pi. Once you done this progress, you can successfully ask your Raspberry Pi questions and Alexa will provide you with answers that she finds using the internet. This makes the Raspberry Pi more useful in everyday situations as long as the Raspberry Pi is connected to the internet. Also, this setup procedure is a little bit complicated due to the fact that you need to type many codes perfectly, or else the process will not work. If you type code in wrong way, the Raspberry Pi will not be connected to Alexa, and therefore will not be able to answer the questions that you ask. 

