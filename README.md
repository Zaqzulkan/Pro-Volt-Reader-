# Pro Volt Reader

Reads analog pin A5 on an Arduino UNO and prints it to the serial monitor (9600 baud).

![Wiring](docs/wiring.svg)

The value is the raw ADC reading from 0 to 1023, not volts yet (so not that "pro"). To get volts, multiply it by `5.0 / 1023.0`.

The PlatformIO project is in the `VR` folder.
