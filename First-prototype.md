# Index  
  
1. [Introduction](https://github.com/EyesOfThings/Hardware/wiki/First-prototype#introduction)  
1. [WiFi Module](https://github.com/EyesOfThings/Hardware/wiki/First-prototype#wifi-module)  
   - [Introduction](https://github.com/EyesOfThings/Hardware/wiki/First-prototype#introduction-1)  
   - [Features of CC3100](https://github.com/EyesOfThings/Hardware/wiki/First-prototype#features-of-cc3100)   
1. [Additional information](https://github.com/EyesOfThings/Hardware/wiki/First-prototype#additional-information)  
  
# Introduction  
  
The main development kit contains the application processor. The image sensor will be connected to this kit through a COTS LDVS-to-MIPI converter. For WiFi and 3G/4G connectivity, miniature SDcards will be connected to the processor kit. These components and boards will be assembled in order to have a working prototype for each of the software partners, plus a fourth backup unit.  
  
The prototype board is the Movidius MV0182 R3 development board. It includes the core Myriad2 SoC, cameras and other ancillary components.  
  
[[images/physicalPrototypeBoard.png]]  
  
WiFi connectivity is added to the board through the TI CC3100 component. This is a chip optimized for the "Internet of Things", released January 2015.  
  

# WiFi Module  
  
## Introduction  
  
Currently efficient options exist for low-power connectivity such as Zigbee and the more recent Bluetooth LE (low-energy). However, video streaming is not supported due to low bandwidth. EoT aims at being both interoperable and flexible, so video streaming must be possible (although not always desirable). EoT will use TCP/IP over WiFi, since it supports video streaming and is widely deployed. Video compression (which can be performed efficiently with the video processor) and low-power features present in the latest WiFi modules prepared for the Internet of Things will be leveraged, having low-power standby modes and fast wake-up times.  
  
## Features of CC3100  
  
The WiFi module was selected for EoT  carefully among a number of candidates. The CC3100 is a low-power (4 μA hibernate, 115 μA deep sleep, 50-230 μA active), easy-to-use, and quick design WiFi module created for the Internet of Things (IoT) with all required protocols integrated. Ti CC3100 module features are as follows:  
  
- WiFi Module consisting of CC3100R11MRGC.  
- WiFi network processor and power-management subsystems.  
- Includes all required clocks, SPI Flash, and passives.  
- Modular FCC, IC, CE certifications save customer effort, time, and money.  
- Completely offloads WiFi and internet protocols from the external.  
- Full on-board TCP/IP (IPv4, IPv6 to follow) and TLS stack.  
- WiFi CERTIFIED modules, with ability to request certificate transfer for WiFi alliance members.  
- Eval modules available from TI.  
  
[[images/wifiModule.png]]
  
# Additional information  
  
Additional information can be checked in following links:

- About [First Prototype](http://eyesofthings.eu/wp-content/uploads/deliverables/EoT_D2.1.pdf)  
- About [WiFi module](http://eyesofthings.eu/wp-content/uploads/deliverables/EoT_D2.4.pdf)  
  
