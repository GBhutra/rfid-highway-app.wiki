Welcome to the rfid-highway-app wiki!

#What is RFID Highway?

The RFID Highway Project is a system intended to improve the process of maintaining road signs and structures along highways. The system makes use of RFID (radio-frequency identification) technology to automatically monitor and record the condition of signs and other structures, such as guard rails, as maintenance vehicles drive along the roads, thus making the entire process much easier, more efficient, and more accurate than manual recording.

#What role does the RFID Highway App fulfill?

The RFID Highway App is what allows maintenance workers to interact with the system. The app runs on a Raspberry Pi 3 Model B through the Firefox browser. The app controls the RFID reader, it allows the user to generate and save reports from maintenance checks, and it provides a visually-friendly interface to see upcoming and successfully read signs in real time. 

#Devices used in this system

The software runs on a Raspberry Pi 3 Model B, which is connected to the official Raspberry Pi 7 inch touchscreen display. The system includes a RasPiGNSS "Aldebaran" expansion board and an external powered GPS antenna for accurate GPS readings. Passive RFID tags are attached to designated signs and structures along highways, which are read using Yagi radio antennas. The radio antennas are connected to an Impinj Speedway RFID reader, which is connected to the Raspberry Pi through an ethernet connection. The entire system is powered using a standard 12 volt DC car charger port.

#Project Goals

The software for this system must be extremely user-friendly. It should require little to no explanation to understand how to use it, and it must be simple enough to operate safely while in a vehicle (in a similar fashion to standard dashboard-mounted GPS units). Additionally, the software must be very fast and extremely stable because it will be used primarily in relatively remote areas.

#Wiki Outline

[Home Page](https://github.com/GBhutra/rfid-highway-app/wiki)

[RFID Technology Overview](https://github.com/GBhutra/rfid-highway-app/wiki/RFID-Technology-Overview)

[RFID Highway Hardware](https://github.com/GBhutra/rfid-highway-app/wiki/RFID-Highway-Hardware)

[RFID Highway Software](https://github.com/GBhutra/rfid-highway-app/wiki/RFID-Highway-Software)

[How it Works](https://github.com/GBhutra/rfid-highway-app/wiki/How-it-Works)

[How to Use](https://github.com/GBhutra/rfid-highway-app/wiki/How-to-Use)