Hardware requirements
=====================
- Micro USB cable
- DART-MX95 SoM(s) and CustomBoard(s)
- Proper power supply
- Personal Computer

Board settings
==============
Connect J22-3(GPIO_IO03 pad, I2C6_SCL_3V3) and j22-8(GND) to oscilloscope

**Please note this application can't support running with Linux BSP!**

Prepare the Demo
================
1.  Connect 12V~20V power supply and JLink Plus to the board, switch SW4 to power on the board
2.  Connect a micro USB cable between the host PC and the J31 USB port on the target board.
3.  Open a serial terminal on the Cortex-M7 serial port with the following settings:
    - 115200 baud rate
    - 8 data bits
    - No parity
    - One stop bit
    - No flow control
4.  Load and start the demo on the M7 using either U-Boot (bootaux) or Linux (remoteproc) per the variwiki guide.

Running the demo
================
When the example runs successfully, the following message is displayed in the terminal:
Since no LED connected to the RGPIO. Please use oscilloscope probe to the pin (J25.4) to check the output (3.3V) to check the output. The output will toggle periodically.
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
 RGPIO Driver example
 The LED is taking turns to shine.
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
