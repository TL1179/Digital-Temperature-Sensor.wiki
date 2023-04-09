## **<p align="center">Arduino Intro</p>**

To test out if my sensors worked I mirrored this project https://www.youtube.com/watch?v=lSVOtoMqtrI.  After getting it to work, I made some minor adjustments to the Arduino code provided to see how parts of the code worked, what would happen if other parts were changed, and tried to understnad having the multiple sensors on one data line.
  There are also two linked githubs that had the libraries for the OneWire communication and code for multiple devices at https://github.com/PaulStoffregen/OneWire and https://github.com/milesburton/Arduino-Temperature-Control-Library.

<p align="center">
  <img src="https://user-images.githubusercontent.com/95442814/229376661-9f7f2b3c-a889-47da-b8e3-02390ab8a558.png" width="400" />
  <img src="https://user-images.githubusercontent.com/95442814/229376677-852dcbc5-eea4-44bc-982f-53aeb9246b6b.png" width="392" /> 
</p>

I set my breadboard up like this with the two sensors in parallel with each other, utilizing the one wire communication.  It ended up working out with the given libraries.  You can see a video of it working at https://youtube.com/shorts/616Ip2BNnMo.  I tried to understand the different components that I would need for the C implementation of this code by taking out the different commands that were being used.<br />
<br />

---------------------------------------------------------------------
## **<p align="center">Arduino Code</p>**

<kbd> <img src="https://user-images.githubusercontent.com/95442814/229375109-04f74d54-d500-40b4-9efc-6fd53d1627ff.png" /> </kbd>

  This printAddress section used the "**deviceAddress**" command.  <br />
<br />


<kbd> <img src="https://user-images.githubusercontent.com/95442814/229375896-31785a0c-dd0f-45e2-80b7-ffe8b00239bf.png" /> </kbd>

  The setup section needed the "**getDeviceCount**" and "**getAddress**" commands.<br />
<br />


<kbd> <img src="https://user-images.githubusercontent.com/95442814/229376118-070290d9-27db-4ab9-ae7a-30fab47467d7.png" /> </kbd>

  The loop section needed the "**requestTemperatures**", "**getAddress**", and "**getTempC**" commands.
In total my library needed to be able to do these 5 commands that were displayed in this Arduino code.<br />
<br />


<kbd> <img src="https://user-images.githubusercontent.com/95442814/229374981-46fb83f5-81c8-47ca-8071-1c72ead2e957.png" /> </kbd>

I attempted to breakdown these two libraries to try and replicate it.  I also found this code that I tried compare to for the libraries https://github.com/nimaltd/ds18b20.<br />
<br />

---------------------------------------------------------------------
## **<p align="center">Library Work</p>**

Sadly my .h and .c files to create a OneWire communication and Sensor Control library failed.  I would say that it was due to the complexity of the systems what I was trying to base mine off of.  Rather than putting the time into just making one sensor work, I invested into the OneWire communication and multi sensor communication that was way to advanced for me.  With https://github.com/nimaltd/ds18b20 github library for instance I didn't realize that there were so many dependencies of different .h files.  This really increased the amount of work because not only was I trying to replicate and understand the base OneWire and Sensor Control files I was also trying to simplify all of the other dependencies for my code.<br />

After spending a great deal more time than I had anticipated I decided to at least explain how I thought that the files were suppose to work.
If we were looking at those base 5 commands the "**deviceAddress**" command needed to be an unsigned 8 bit data.  The program needed to search the wire for valid addresses.  When those valid addresses were found, that meant there was a chip with that address and you could also use this to "**getDeviceCount**" because you could count how many there were depending on how many valid addresses were found.  The "**getAddress**" would also be able to utilize this if the address were put into an array, so that if there were n devices you could call each one which has a n value to call it's saved address.  The next parts of "**requestTemperatures**" and "**getTempC**" would deal more with the data coming from the sensors.  The "**requestTemperatures**" would need to take each address and then send to the sensor for its data, it would then save this in an array of equal size as the one mentioned before until it had gone through the amount of sensors that it had.  Finally, the "**getTempC**" command needs to take these stored values and then from what I can find it seems that the value that the sensor has divided by 128 gives the Celsius temperature.  <br />
<br />