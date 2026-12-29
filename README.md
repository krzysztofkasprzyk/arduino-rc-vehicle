# Radio-Controlled Vehicle · Remote and Receiver

Two custom PCBs communicate over an nRF24L01 radio link. The handheld unit sends driving commands and drives an OLED display. A separate Arduino sketch receives commands on the vehicle.

**Technology stack** · Arduino C++, nRF24L01, RF24, SPI, I²C, Adafruit GFX, SSD1306

## How it works

A change on the handheld controller becomes a radio message. The receiver interprets that message on the vehicle side. The two sketch folders mirror the two physical boards, so the display code stays with the remote.

| Unit | Arduino sketch | Hardware files |
| --- | --- | --- |
| Remote | [pilot_kod](firmware/pilot_kod/pilot_kod.ino) | [Remote PCB](hardware/Pilot%20-%20PCB.zip) |
| Vehicle | [autko_kod](firmware/autko_kod/autko_kod.ino) | [Driver PCB](hardware/Driver%20for%20car%20-%20PCB.zip) |

Open each sketch separately in Arduino IDE. Both require RF24. The remote also uses Adafruit GFX and SSD1306 with the local [graphics header](firmware/pilot_kod/graphic.h). Check the pin assignments against the board before uploading.

![Hardware photograph](hardware/vehicle.jpg)

## Project photos and diagrams

![image](https://github.com/kkkasprzyk/Remote-Controlled-Vehicle-with-Pilot/assets/56090710/c539ed23-8be3-4e8b-abd7-b26e50f65cf8)

![image](https://github.com/kkkasprzyk/Remote-Controlled-Vehicle-with-Pilot/assets/56090710/a269e6d0-af9c-4c16-9d8a-7a6b711c4e6b)

![image](https://github.com/kkkasprzyk/Remote-Controlled-Vehicle-with-Pilot/assets/56090710/d7f95ac9-21cd-4a15-bdd3-1feeeee121c7)

![schemat_sterownika_praca_dodatek](https://github.com/kkkasprzyk/Remote-Controlled-Vehicle-with-Pilot/assets/56090710/43f565ee-5171-4c2e-8140-c9ded8728f60)

![schemat_pilota](https://github.com/kkkasprzyk/Remote-Controlled-Vehicle-with-Pilot/assets/56090710/07b54291-e9bb-4f42-9991-21538a89e3e0)

![stero_foto](https://github.com/kkkasprzyk/Remote-Controlled-Vehicle-with-Pilot/assets/56090710/f85b9a14-9282-48f8-8af6-0aa7ba1ea82d)
