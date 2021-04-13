# Welcome to the Mirru-arduino wiki!

Here we will go over the basics of 3D printing and assembling the Brunel Hand.

## **1. Getting Started**

First you need to head over to [this link on thingiverse](https://www.thingiverse.com/thing:3000641/files) and read all about the Brunel Hand.
Here are some things you need to know in order to make a Prosthetic Hand that is compatible with our project : 

We use the same motors listed in the bill of materials from Open Bionics but we use [the PQ12-R servo version](https://www.actuonix.com/Actuonix-PQ12-R-micro-linear-servos-for-RC-p/pq12-r.htm). We use the 6V 63:1 gear ratio version.
 Open Bionics uses the PQ12-P version, which are different, they require a special circuit in order to read the feedback from the motors. We use the servo version which is much easier to work with. Open Bionics used to sell a circuit board made for the Brunel Hand but they don't anymore, so we used an arduino board for our project. 

In order to build the Brunel Hand, you need to purchase the additional hardware listed in the bill of materials, on the Brunel Hand Thingiverse page. 
If you want to build our version of the Brunel Hand, here are the additional parts you will need to purchase : 

- [6V Nimh Battery pack](https://www.amazon.fr/Hootracker-2400mAh-Rechargeable-Battery-Vehicles/dp/B085WVBYXK/ref=sr_1_4?__mk_fr_FR=%C3%85M%C3%85%C5%BD%C3%95%C3%91&dchild=1&keywords=nimh+700mah+6v&qid=1618328407&sr=8-4)
- [Adafruit ESP32 Feather Board](https://www.adafruit.com/product/3405)
- [12x12X7.3mm Momentary pushbutton](https://www.amazon.fr/gp/product/B08FJ6GDZK/ref=ppx_yo_dt_b_asin_title_o02_s00?ie=UTF8&psc=1)
- [Regular 5 mm Led](https://www.amazon.fr/YIXISI-%C3%A9lectroluminescente-color%C3%A9e-luminosit%C3%A9-couleurs/dp/B08FJ6VC8M/ref=sr_1_6?dchild=1&keywords=5+mm+led&qid=1618328673&sr=8-6)
- [3v Linear Voltage Regulator](https://www.adafruit.com/product/2165)


## **2. 3D Printing the Brunel Hand**

Choose which model you want to print ( right hand or left hand ) and print all the necessary components. You can find a list of all the components needed in the assembly instructions on the Thingiverse page. 
We had to modify some files a little bit so that it would fit our project, so instead of printing the version you can find on thingiverse, you should print the versions available in this repository. 

Here are the files :  

- Modified end cap ( Actuonix updated their model of servomotors and we had to redesign the end caps so they would fit the new version ) 

[Modified End Cap](https://github.com/mirru-app/mirru-arduino/blob/main/Modified%20Servo%20Shaft%20adapter.stl) ( the file is the same for the left and right hand ) 


- Modified Motor cover ( we had to modify the motor cover in order to be able to fit the Feather Esp32 arduino board inside the hand ) 

[Right Hand Version](https://github.com/mirru-app/mirru-arduino/blob/main/Right%20Hand%20motor%20cap.stl) -- [Left Hand Version](https://github.com/mirru-app/mirru-arduino/blob/main/Left%20Hand%20motor%20cap.stl)


- Modified Palm cover ( we had to modify the Palm so that we could fit the button and Led for our design ) 

[Right Hand Version](https://github.com/mirru-app/mirru-arduino/blob/main/Right%20Hand%20Brunel%20Hand%20Palm%20With%20Button.stl) -- [Left Hand Version](https://github.com/mirru-app/mirru-arduino/blob/main/Left%20Hand%20Brunel%20Hand%20Palm%20With%20button%20and%20LED.stl)



## **3. Assembling the Brunel Hand**



