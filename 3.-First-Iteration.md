# First Prototype of system

Initial Design:
* Two ultrasonic sensors mounted on sides of mirror to allow interaction
* Glass two way mirror 
* Monitor
* Raspberry Pi loaded with Smart Mirror operating system
* Heart Rate sensor (Fitbit connected with bluetooth)
* NFC shield and Arduino

<p align="center">
<img  src="https://github.com/hubbarr/Smart_Mirror/blob/master/iteration1.PNG">
</p>
<br>
Our first iteration followed our proposal very closely. As we researched smart mirrors we found the Smart Mirror operating system which had predefined modules that would allow us to control the mirror in the ways we desired: 
<br>
<br>
* Magic Mirror operating system can be found here: https://magicmirror.builders/
<br>
* Ultrasonic sensor module: https://github.com/Matzefication/MMM-Move
<br>
* Fitbit module: https://forum.magicmirror.builders/topic/6/mmm-fitbit
<br>
<br>
Upon testing the ultrasonic sensors with the hand control we found them to be inaccurate and inconsistent, interfering with each other and the surrounding environment. We decided to replace the ultrasonic sensors with 4 break beam sensors which can be found in the second iteration of the design. 
