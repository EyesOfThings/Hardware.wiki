# Index  
  
1. [Introduction](https://github.com/EyesOfThings/Hardware/wiki/Factor-form-board#introduction)  
1. [Technical Specifications](https://github.com/EyesOfThings/Hardware/wiki/Factor-form-board#technical-specifications)  
   - [Physical](https://github.com/EyesOfThings/Hardware/wiki/Factor-form-board#physical)  
   - [Interfaces](https://github.com/EyesOfThings/Hardware/wiki/Factor-form-board#interfaces)  
   - [Power delivery](https://github.com/EyesOfThings/Hardware/wiki/Factor-form-board#power-delivery)  
   - [Open source software](https://github.com/EyesOfThings/Hardware/wiki/Factor-form-board#open-source-software)  
1. [Additional information](https://github.com/EyesOfThings/Hardware/wiki/Factor-form-board#additional-information)  
  
# Introduction  
  
The final [EoT](http://eyesofthings.eu/?page_id=228) factor-form board device is a is a custom-designed 8-layer high density PCB, optimised for low cost, size and power efficiency. All processing and control is performed by the low-power Myriad2 MA2450 VPU. The system supports always-on vision processing using a range of low-power visual sensors AMS International AG/Awaiba NanEye2D (250x250 pixel @60FPS ~5mW) and NanEyeRS (680x680 pixel @50FPS ~13mW), Himax HM01B0 (320x320 pixel @30FPS <2mW; 160x120 pixel @30FPS 1.1mW) along with the Sony MIPI IMX208 high resolution sensor (1080p 60FPS).  
  
Additional peripherals such as a tri-axial gyroscope, tri-axial accelerometer, magnetometer, and microphone enable a progressive activation approach for the processing of ‘interesting’ events. Based on the sensor data and the information extracted from visual processing and neural inference, decisions coupled with relevant metadata can be communicated via the integrated low-power Wi-Fi module to external devices or to the cloud. In personal assistant use-cases, audio cues for prompting and notification are enabled via a complete on-board audio codec. Integrated level shifters expose motor control pins for glueless, yet generic, robotic control (GPIOs, PWMs, I2C, UART). By combining Myriad2, sensors, low-power board design and energy efficient component selection, the EoT platform can run for up to 24 hours from a fully charged Lithium-ion Polymer (Li-Po) battery. USB and encrypted micro-SD functionality support rapid development and secure data logging modalities.  
  
[[images/scheduleFinalEoT.png]]  
  
# Additional information  
  
Additional information can be checked in following links:  
  
- About [EoT product brief](https://github.com/EyesOfThings/Hardware/blob/master/FFBoard/EoTproductbrief.pdf)  
  