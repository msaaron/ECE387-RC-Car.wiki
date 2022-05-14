The goal of this project is to create a custom method of controlling an RC car. In the proposal, I had stated that I would be using an ATmega328p-based board for both the transmitter and receiver. I decided to use a Raspberry Pi Pico for the receiver in the car instead due to its price, availability, and versatility. I had also stated that the accelerometer to read hand movements would be attached to the driver's hand, but I ultimately decided against this because it would make driving the vehicle difficult. This project is different than many other RC projects due to the input control method I have chosen. Many use joysticks or IR remotes. Using tilt controls is an engaging and fun way to make something new and exciting again.

<img src="https://user-images.githubusercontent.com/13080357/168406244-b99a9fa5-ef47-4cc5-871e-316ac55495df.jpg">

## Demonstration
The demonstration video can be found here: https://youtu.be/R_OJHGi5Ao4

## Hardware Design
### Car
I wanted to avoid using breadboards as much as possible, especially for the components that would be moving in the car. This was for both compactness and durability. I used a small perfboard and soldered all of the car's components to it. These parts include:
* Raspberry Pi Pico (microcontroller)
* nRF24L01+ (transceiver)
* Mini L298N (motor driver)

Here's a photo of all the components mounted in the car.

<img src="https://user-images.githubusercontent.com/13080357/168405960-ce240d42-5540-4d63-b945-00f58cae8062.jpg" height="500px">

To actually get the car moving, I used the existing motors and their respective wiring, as well as the original battery pack and connector. The voltage of the battery pack is within the acceptable power supply range for the Pico, which includes a 3.3 V regulator.

Here's a view underneath the perfboard.

<img src="https://user-images.githubusercontent.com/13080357/168406166-45742af0-dab4-4033-b02a-2f9b950d0d21.jpg" height="500px">

### Remote
For the remote, I connected the following components to an Arduino Uno:
* nRF24L01+ (transceiver)
* MPU-6050 (accelerometer/gyroscope)
Although somewhat unideal, simply holding the MPU-6050 by the wiring seems to be a good method of accurately controlling the car.

<img src="https://user-images.githubusercontent.com/13080357/168406354-1f3767cc-cc36-4495-95a7-1716dabf8a59.jpg" height="500px">

## Software
I developed the car firmware using the [Raspberry Pi Pico SDK](https://github.com/raspberrypi/pico-sdk) in C++. This made it easy to use the [RF24](https://github.com/nRF24/RF24) library, which recently added support for the Pico. The program for the remote was written using the traditional Arduino IDE using their default libraries.

## Challenges
I faced a few large challenges in developing this project. One of the biggest was the inconsistent performance of the nRF24L01+ transceivers. I was able to transmit from the car to the remote successfully, but going the other way only worked every so often. I attempted to replace both transceivers and running examples from the RF24 library to make sure I had everything set up correctly. I added a 4.7 uF capacitor across the VCC and GND lines to the receiver on the car, but that didn't relieve the issue either. I ultimately had to resort to brute-forcing the remote control signal continuously, sending around 100 per second, hoping at least some would get through, and it worked.

Another challenge involved the motor driver. I had initially selected the L293D 16-pin DIP. It wasn't able to pass enough current for the motors to overcome the weight of the car, however. After further research, I found the miniature version of the L298N. After replacing the chip, the motors ran at full speed with no issues.

## Usage
To control the car, simply tip the accelerometer in the direction you'd like it to go. The front wheels will turn accordingly, and the rear wheels will spin in the desired direction. To stop, hold the accelerometer board level.

## Results
Overall, the implementation of this project was fairly successful. The response time isn't the best, and the motor driver tends to heat up after a while, but the concept was successfully executed. The driver is able to control the car using tilt gestures and no additional input.

## References
* [RF24 Library](https://github.com/nRF24/RF24)
* [Raspberry Pi Pico SDK](https://github.com/raspberrypi/pico-sdk)
* [Tilt sensing formula](https://wiki.dfrobot.com/How_to_Use_a_Three-Axis_Accelerometer_for_Tilt_Sensing)