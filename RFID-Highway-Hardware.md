#Overview

The RFID Highway system is designed to be fully operated and powered in standard road maintenance trucks. Additionally, the entire system is intended to be simple and flexible enough to be moved to and installed in a vehicle in a matter of minutes with no specialized training or knowledge required. The system consists of a Raspberry Pi 3, a RasPiGNSS GPS expansion board for the Raspberry Pi, a 7 inch touchscreen display, an RFID reader module, radio antennas, and a powered GPS antenna.

##System Set Up

******** include pictures of raspberry pi setup in car as well as the antennas

#Raspberry Pi

The primary hardware component of the RFID Highway system is the Raspberry Pi 3 Model B. All of the expansion boards / modules used for this system are connected and powered through the Raspberry Pi, and the RFID Highway app itself runs directly in an internet browser on the Pi. The browsers tested to work are Iceweasal (Firefox) and Chromium. 

While in use the Raspberry Pi is controlled primarily through touch controls, but a standard wired or wireless keyboard and mouse can be used as well. 

The specifications and features for the Raspberry Pi are listed below:

* 1.2 GHz 64 bit quad-core ARMv8 CPU
* 802.11n Wireless LAN
* Bluetooth 4.1
* Bluetooth Low Energy (BLE)
* 1 GB RAM
* 4 Full USB Ports
* 40 GPIO Pins
* Full HDMI and Ethernet Ports

#RasPiGNSS Expansion Board

The RasPiGNSS "Aldebaran" expansion board is what allows the system to be operated with very accurate GPS positioning. The expansion board includes an NV08C-CSM integrated satellite navigation receiver module and is capable of decimeter-level accuracy for GNSS (Global navigation satellite system) positioning under ideal sky conditions. This expansion board is connected to and powered by the Raspberry Pi through the first 26 GPIO pins on the Pi itself, and it uses a UART serial connection. Additionally, an external GPS antenna is required to utilize the expansion board, which is connected to the RasPiGNSS through an SMA cable. 

#RFID Reader Module

The RFID Highway system uses the ThingMagic Mercury 6e (M6e) UHF RFID reader module for all of the RFID tag readings. This particular reader module was used because its small form-factor enabled the device to be contained as a single unit, and it offers a high level of performance. It features four antenna ports (MMCX connectors) and an option for either serial or USB interfaces. This reader module supports a UHF (ultra-high frequency) RFID range of 860-960 MHz in addition to multiple RFID read protocols, including EPCglobal Gen 2 ISO 18000-6C, ISO 18000-6B, and IP-X. The module requires 5 volts to operate, which allows it to be powered through the Raspberry Pi.

#Display

The display used for the RFID Highway system is the official 7-inch Raspberry Pi touchscreen display. The display has a resolution of 800x480 and is connected to the Raspberry Pi via an included adapter board. The display is powered through the Raspberry Pi's GPIO ports and it interacts with the Pi through the DSI port using a ribbon cable. Drivers included in the most up-to-date version of the Raspian OS support 10-finger touch controls as well as an on-screen keyboard. The RFID Highway app is designed to be very touch-friendly and able to be operated entirely using the touchscreen controls of the Raspberry Pi display.

The entire device (Raspberry Pi, RasPiGNSS board, and ThingMagic RFID reader module) is contained within the case of the display (located on the back of the display), and is mounted to the dashboard of the vehicle in use using a standard car GPS mounting device. ************ either friction pad or suction cup, need to get case first ******************

#Antennas

Two types of antennas are employed in the RFID Highway system; RF (radio-frequency) antennas and a GPS antenna.

##RF Antennas

The RF antennas currently used and tested with the system are Yagi YA9-9 directional antennas. These antennas are rated at 9 dBi with a frequency range of 860-960 MHz. They are connected directly to the ThingMagic M6e reader module using N-type to MMCX cables. The RF antennas are mounted on the vehicle in such a way that they are perpendicular to the vehicle (pointing to the sides of the road), with one antenna on either side of the vehicle. They are mounted at a height range of 7-8 feet from the ground. The current mounting system utilizes a magnetic pad attached to the roof for one antenna, and a window-mounted unit that uses clips and suction cups for the other antenna. ******* Mounting system subject to change.

##GPS Antenna

The RasPiGNSS expansion board requires the use of an external active GPS antenna for its GNSS readings. The antenna used and tested with the RFID Highway system has a gain of 28 dB and a bandwidth of 10 MHz. This antenna is connected directly to the RasPiGNSS board via an SMA connection. The antenna simply needs to be on top of the vehicle for the most accurate GPS readings possible. The antenna used in the RFID Highways system thus far has been magnetic and is placed on the center of the roof of the vehicle, but other mounting or positioning options are viable as well.