Welcome to the ECE-387---Wireless-Remote wiki!

The wireless remote is a simple to set up arduino project. Using the RCSwitch library for Arduino and some self-written code a virtually infinite button remote is able to be created. The following wiki will walk you through every step of getting your own remote set up and ready to go as well as links to everything you will need to purchase. Also included will be larger projects that can utilize wireless communication.

What you will need:

First make sure you have a computer with Arduino's software on it

Two(2) Arduino's - I used two Uno's but any Arduino should work

One(1) 433MHz Receiver

One(1) 433MHz Transmitter

Two(2) Printer USB cords - This allows communication from computer to arduino

Two(2) Breadboards - This is where the circuit will be set up

Four(4) Button - This allows user input from one Arduino to the other

Four(4) LEDs - For my project this just demonstrates that it is working

Eight(8) 120 Ohm Resistors

Eighteen(18) Varying length wires

If you have none of the materials listed above, expect to pay around $70 if purchasing from Amazon only. 

Alright! Once you have gathered all of the material it is time to start referring to other images and sources on this wiki page. Below you will see the order in which to go to each source and the directions to follow for each step. You're already half way finished!

Step One: Build the circuits. Refer to the images labelled transmitter_circuit and receiver_circuit. Follow these precisely and your code should make the module work immediately. If you prefer different pins simply change the code accordingly.

Step Two: Go to http://www.instructables.com/id/Arduino-433Mhz-Wireless-Communication-Rc-Switch/ After downloading simply open the Arduino IDE and install the library into your Arduino software.

Step Three: Copy and past the two sets of code labelled transmitter_code and receiver_code into the Arduino IDE.

Step Four: Upload the code to the circuits, be sure to load transmitter_code to the transmitting Arduino and the receiver_code to the receiving Arduino.

The video below should give you an idea of what your project should do.
https://www.youtube.com/watch?v=PnpVkA4EzLk

The transmitter transmits a bit-sequence, or more basically, a unique number for each button pressed. When the button is not pressed the transmitter is constantly sending a unique number out saying that nothing is being pressed. The receiver takes in these numbers and matches the unique code to a function, in this case turning on an LED. When a button is not being pressed on the transmitter it is doing the same, but telling the receiver not to do anything. This is similar to how most wireless remotes work, and therefore can be easily changed for different functions. LEDs in this case are very simple but represent a greater idea and allow for easy expandability and function. 

Okay! This should conclude your project. When a button is pressed the corresponding LED should turn on and then turn off when the button is released. Each button you press should correspond to a different LED. The amazing part of this project is its expandability. By this I mean you can use this to create a remote control car, nurf gun turret, airplane, helicopter, or even a car's key fob. All of these projects would simply require changing the LEDs out for other things such as motors or latches.

I hope you have found this wiki helpful, the sources I used for the project are listed below. The code from their websites are heavily modified by me and will not work with the set up of this tutorial. However they do link to other great resources for many more cool project ideas.

Sources:
http://www.electronicsmayhem.com/?p=100
http://randomnerdtutorials.com/rf-433mhz-transmitter-receiver-module-with-arduino/
https://www.amazon.com/gp/product/B01DKC2EY4/ref=oh_aui_detailpage_o07_s00?ie=UTF8&psc=1
http://www.instructables.com/id/Arduino-433Mhz-Wireless-Communication-Rc-Switch/



