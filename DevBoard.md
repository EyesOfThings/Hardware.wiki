# Index  
  
1. [EoT DevBoard Kit Contents](https://github.com/EyesOfThings/Hardware/wiki/DevBoard#eot-devboard-kit-contents)  
1. [DevBoard Powerup Sequence](https://github.com/EyesOfThings/Hardware/wiki/DevBoard#devboard-powerup-sequence)  
1. [Additional information](https://github.com/EyesOfThings/Hardware/wiki/DevBoard#additional-information)  
  
# EoT DevBoard Kit Contents  
  
- Power supply unit (Input: 120/240V AC: Output: 5V, 3A DC)  
- EoT DevBoard  
- NanEye 2D sensor and connector  
- Mv200 dual camera daughterboard (SN200)  
- Mv198 power measurement daughterboard (SN198)  
- TI CC3100 WiFi module  
- Olimex JTAG interface and JTAG cable  
- Tripod and mount  
  
# DevBoard Powerup Sequence  
  
After applying power by connecting the PSU to the power jack (centre pin positive) on the EoT DevBoard the following sequence should be observed:  
  
1. D14 should be immediately illuminate  
1. After a delay of 2s the following LEDs should simultaneously illuminate:  
   - D11, D12 on the EoT DevBoard  
   - PWR, nHIB and RST and the C3100 WiFi module Powerup complete.  
  
[[images/powerupDevBoard.png]]  
  
Note that there is no ON/OFF switch on the EoT DevBoard. Power-up/power-down is achieved by connecting/disconnecting the PSU to/from the power jack on the DevBoard.  
  
# Additional information  
  
Additional information can be checked in following links:  
  
- About [all board's components](documents/EoT DevBoard Rev1 Photos1.pdf)  
- About [getting started](documents/GettingstartedonEoTDevBoard_1.1.pdf)  
  