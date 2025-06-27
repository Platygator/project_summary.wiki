# Solar powered fountain

[Back to main](Home)

My mum has a large tin bucket in her garden with a small fountain inside. I always enjoyed the ambient splashing sounds and wanted to make one for myself. 

I took inspiration and also opted for a tin bucket. Further, I thought it would be an interesting challenge to make it solar powered. I had a small DC pump from another retired project to reuse. Only downside is that it cannot run continuously but at maximum 30min on/off cycles. Therefore, I had the need for a controller and while I was already at it I added a small temperature and humidity sensor to it.

For simplicity I decided to run the motor directly off the solar panel. The controller however got a small backup battery to make it through the night or a rainy day, even tho losing power is technically not an issue.

The electronics have the following features:
* ESP8266 as microcontroller with WIFI functionality
* Temperature and Humidity measurement using DHT10 Sensor
* 20W 12V nominal solar panel
* Adafruit battery charge controller to keep the power for the microcontroller flowing.
* Voltage divider to get solar panel voltage
* Relay to control the 12V pump. Needed a capacitor to deal with peak inrush currents.

All electronics are packed into a 3D printed waterproof housing as seen in the picture below. The box itself has magnetic feet to keep them nice and tidy against a metal H beam in our garden.

<img width="300" alt="pump controller inside" src="(https://github.com/user-attachments/assets/756e9d83-fcfb-495d-98e7-1fa8c004d5f4" />
<img width="300" alt="pump controller outside" src="https://github.com/user-attachments/assets/eea04ad4-3828-4d56-ab6c-6edb8951e8b9" />

To create a tight fit of the lid, I added a groove in which I inserted silicone.

<img width="300" alt="Seal" src="https://github.com/user-attachments/assets/096bb8a7-2547-499b-88f4-d7318396e2f0" />
<img width="300" alt="Seal cut" src="https://github.com/user-attachments/assets/eb869d86-e19c-4ca1-8917-4e76ea535faa" />

At last I needed to write the firmware, which has the following features:
* During the day the pump is cycled on and off in a 30 minute interval. During that time the battery is not charged to not divert any power.
* In case the solar panel does not provide enough power, the pump is stopped. This is detected by monitoring the voltage of the solar panel.
* A webpage is published under a static IP which gives the user access to some controls and readout of important parameters.
* Every night the time is synced with the timeserver of my router.

<img width="300" alt="Interface" src="https://github.com/user-attachments/assets/d83a605a-d552-489b-817e-e3e3645579f6" />

Currently the project is in a test phase and there are some improvements I will work on before publishing schematics and code.