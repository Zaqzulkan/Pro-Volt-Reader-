# Pro Volt Reader

The "Pro" is doing a lot of work here. An Arduino UNO reads the analog pin A5 and prints the raw number to the serial monitor.

It prints 0 to 1023, not volts. For volts, multiply by `5.0 / 1023.0`. I figured that out one project later, in the [temperature sensor](https://github.com/Zaqzulkan/LM-Temp-Sensor).

**Hardware:** Arduino UNO and anything between 0 and 5 V on A5. A potentiometer is perfect.

**Run it:** open the `VR` folder in PlatformIO, upload, and open the serial monitor at 9600 baud.

One of my first sketches. Archived, but not forgotten.
