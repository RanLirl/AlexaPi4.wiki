
# Project Objective

The project objective is that how to install MQTT on raspberry pi, then the publishers can send the message to subscribers through the MQTT Broker.
***


# Components

* A Raspberry Pi

* A SD Card

* A USB Cable

Download Link 

Putty: http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html
***


# Setup Procedure

1.Link your raspberry pi to your computer by using USB Cable. 

2.Find the COM PORT, and type it to the putty window. 

3.Open a terminal window. Then just type your login username as “pi”, and password as “raspberry”. 

4.Type “ifconfig”, and find your IP address.
 
5.Copy your IP address to the putty.

6.Open a new terminal window.

7.Copy and paste “mkdir mosquito”.

8.Copy and paste “cd mosquito”.

9.Copy and paste “ wget http://repo.mosquitto.org/debian/mosquitto-repo.gpg.key”.

10.Copy and paste “sudo apt-key add mosquitto-repo.gpg.key”.

11.Copy and paste “cd /etc/apt/sources.list.d/”.

12.Copy and paste “sudo wget http://repo.mosquitto.org/debian/mosquitto-jessie.list”.

13.Copy and paste “sudo apt-get install mosquitto git python-pip”.

14.Copy and paste “service mosquitto status”.

15.Copy and paste “sudo pip install paho-mqtt”.

16.Copy and paste “cd /home/pi/mosquito”.

17.Copy and paste “git clone https://github.com/pradeesi/MQTT_Broker_On_Raspberry_Pi”.

18.Copy and paste “cd MQTT_Broker_On_Raspberry_Pi”.

19.Copy and paste “nano  publisher.py” if you are a publisher, or copy and paste “nano subscriber.py” if you are a subscriber.

20.Go to https://github.com/mqtt/mqtt.github.io/wiki/public_brokers”, and check the public IP address. Then copy it to the terminal window.

21.Copy and paste “python subscriber.py” if you are a subscriber, or copy and paste “python  publisher.py” if you are a publisher.

22.Finally, the publisher can send message to the subscriber through the MQTT.
***



# Summary

After you did the all the steps, you can have a communication between the publishers and the subscribers by using the MQTT. 
 

