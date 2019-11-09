Welcome to the AutoDoggyDoor wiki!

# About the Project
The concept for this project was to create a pet door that would allow your pet to exit/enter your home with restrictions. Additionally, the pet door would ensure that unwanted pests couldn't enter through the door.

## Overview
The system consists of a traditional pet door equipped with a locking mechanism and sensors to allow for smart entry/exit capability. One sensor detects the presence of the pet, while another is configured to notify the system that the pet has entered or exited the pet door. The system also detects certain types of weather conditions via a weather API. Utilizing the pet presence detector, weather information, and the user configurable time schedule, the system decides when it is appropriate to unlock/lock the pet door. The input for the time schedule and other settings is retrieved by the embedded HTTP server.

## How it Works
### Pet Presence Detection
The pet presence detector is realized through the use of two Xbee modules. The Xbee modules are used to estimate proximity through RSSI (received signal strength indicator) values. The idea is that one Xbee is mounted within a few inches of the pet door while the other is located on the pet's collar. The Xbee near the door continuously pings the Xbee on the collar and listens for a response. The RSSI associated with the response is then used to estimate distance through the [inverse square law](https://en.wikipedia.org/wiki/Inverse-square_law). To mitigate the risk of pests entering the home, the door remains locked whenever the pet is away from the door.

### Pet Entry/Exit Detection
While the proximity estimation can determine if the pet is close, it can't determine if the pet passed through the door. To determine entry/exit, an HCSR04 ultrasonic sensor is located on the inside of the door facing downward. Using a filtering algorithm, the software can determine when the pet passes through the door, and therefore, know if the pet is inside or outside.

### Weather Monitor
Anyone with a pet knows that cleaning muddy paw prints off the carpet isn't a good time. To mitigate this issue, the system is capable of determining the weather conditions in the user's area. This is done through HTTP requests to the OpenWeatherMap weather API. Once the user has configured their location by entering their ZIP code into the embedded web server, the weather conditions for their area can be determined. If there is rain in their area, the door will lock the pet inside.

### Time Schedule
Most people don't want their pet to be outside while they're sleeping or away. To make this possible, the user can configure restricted times for each day of the week through the embedded HTTP server. During these times, the door will remained locked forcing the dock to stay inside.

### Allowing the Pet Inside
As mentioned, it is important for the software to know if the pet is inside or outside. In the case that it is inside, locking the door through one of the restrictions is always fine. However, if the pet is outside, the pet must be able to re-enter the home no matter the restrictions.

## Photos
* [HW-1](https://drive.google.com/file/d/1nzc1G5crAyaoSo74oktByRunU8ffctq2/view?usp=sharing)
* [HW-2](https://drive.google.com/file/d/17pjgnftMJU3Ce1IeZkkTHvF7BteZAL5W/view?usp=sharing)
* [HW-3](https://drive.google.com/file/d/1g6bfe3BCL0M5EWPMAPwOkwTMed0nm_rQ/view?usp=sharing)

## Demo
[Operation overview](https://drive.google.com/file/d/1Ky8zYDxNp7qO7Ar2_B8QZJFUE8BPnF5T/view?usp=sharing)

## Components
### SW
SW Development Tools:
* MCUXpresso IDE 10.3.0_2200
* Arduino Sketch Editor

Embedded OS, Middleware, and SDK drivers:
* Amazon FreeRTOS 10.0.1
* lwip v2.1.x
* Clock v2.1.0
* Common v2.0.1
* Enet v2.2.3
* Ftm 2.1.0
* Gpio 2.3.1
* Port 2.1.0
* Rtc 2.1.0
* Sim 2.1.0
* Smc 2.0.4
* Uart 2.1.6

Web APIs:
* [Time](http://worldtimeapi.org/)
* [Weather](https://openweathermap.org/api)

Libraries:
* [cJSON](https://github.com/DaveGamble/cJSON)
* [xbee ansic](https://github.com/digidotcom/xbee_ansic_library)

### HW
* FRDM K64F: https://www.nxp.com/docs/en/data-sheet/K64P144M120SF5.pdf
* Linear Actuator: https://www.amazon.com/uxcell-Push-Frame-Solenoid-Electromagnet/dp/B07CTN813P
* Xbee RF Module: https://www.sparkfun.com/datasheets/Wireless/Zigbee/XBee-Datasheet.pdf
* Ultrasonic Sensor: https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf
* MOSFET FQP30N06L: https://cdn.sparkfun.com/datasheets/Components/General/FQP30N06L.pdf
* Arduino Uno: https://store.arduino.cc/usa/arduino-uno-rev3
* Xbee Arduino Shield: https://www.sparkfun.com/products/12847





