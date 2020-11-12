This page will describe the thoughts behind the hardware and how it works. 

The microcontroller used for the armband is the [ESP32 Feather](https://www.digikey.dk/product-detail/da/adafruit-industries-llc/3591/1528-2514-ND/8119805)


***
**Disclaimer: There will not be a detailed description of all schematics and electronics design but an overview of the elements used and the functionality of these.**
***

For each block diagram an explanation of the path and some of  the critical components will be mentioned.

### Block diagram of sEMG hardware
![sEMG Block diagram](https://github.com/JacobNoergaard/Exoaider/blob/main/wikiImages/semgBlock.jpg)

- For each sEMG sensor there are three probes; two sensors and one reference
- The two sensors are connected to the two inputs of the differential amplifier (INA121UA)
  - This will help omitting external noise since the signals from the muscles are so low and thus very prone to noise
- To specify the bandwidth of the signals are filtered through a 20 Hz high-pass filter and a 500 Hz low-pass filter and thus get a bandwidth from 20 to 500 Hz which will require a sampling rate of 1 kHz (Nyquist's law) (MAX44245ASD for both filters)
- The signals are then fed into an ADC (ADSS688IDBT) which converts to a digital signal and sends the signal via SPI to the ESP32

### Block diagram of FSR hardware
![FSR Block diagram](https://github.com/JacobNoergaard/Exoaider/blob/main/wikiImages/fsrBlock.jpg)

- As for the sEMG's the FSR signals are fed into a differential amplifier (LM324AD) which takes one input from the FSR sensor and one from a DAC (MAX525BCAP) which takes a signal from the ESP32
  - This makes it possible to calibrate the FSR signal from the ESP32 by changing the voltage on the second input of the differential amplifier.
- The signals are then fed into an ADC (ADSS688IDBT) which converts to a digital signal and sends the signal via SPI to the ESP32 

### Block diagram of IMU connection
![IMU Block diagram](https://github.com/JacobNoergaard/Exoaider/blob/main/wikiImages/imuBlock.jpg)

- Since the IMUs are a simple setup with a breakout-board, the only connections needed are the SPI connections