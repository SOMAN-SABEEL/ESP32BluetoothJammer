# ESP32 Bluetooth Signal Jammer

The Arduino IDE file `BluetoothJammer.ino` and schematics in this repository are from a Bluetooth signal jamming device which was used for radio channel hopping demonstration purposes in a controlled environment and for educational purposes only.

## ⚠️ LEGAL WARNING

This repository is for educational purposes only. NEVER build or use a signal jamming device as they can interfere with public safety communications and emergency services. In almost all countries the manufacture, use and/or possession of a signal jammer like this is strictly prohibited by law. Intentional interference with wireless signals can and has resulted in severe penalties.

## Description

The setup below uses an ESP32 WROOM-32 dev board and 2x NRF24L01 radio modules for transmitting. The code can easily be tweaked to interfere with anything that uses the 2.4GHz band (e.g. WiFi, drones etc).

## Parts List

All the parts that would be needed to build this device again are available on AliExpress and linked below.

- [ESP32 WROOM-32 Dev Board](https://s.click.aliexpress.com/e/_c2xSp2Cz)
- [2x NRF24L01+PA+LNA 2.4GHz Modules](https://s.click.aliexpress.com/e/_c364IVEN)
- [2x Capacitors (10µF – 47µF)](https://s.click.aliexpress.com/e/_c342ELBR)
- [Breadboard](https://s.click.aliexpress.com/e/_on6KzoP)
- [Jumper Wires](https://s.click.aliexpress.com/e/_ooo7z5h)
- [20W USB Power Bank for Power Supply](https://s.click.aliexpress.com/e/_c3vibNvT)

## Wiring Diagram

The code is setup to work using the wiring shown below and will run with no adjustments needed. Before powering an NRF24L01 module make sure an antenna is plugged in, otherwise the amplifier will be burned out and the module will be destroyed.

<img src="https://github.com/stuthemoo/ESP32BluetoothJammer/raw/main/Images/wiring-breadboard.png" width="1000" alt="Breadboard Wiring Diagram for Bluetooth Signal Jammer">

## Photos

### Working Breadboard Prototype

<img src="https://github.com/stuthemoo/ESP32BluetoothJammer/raw/main/Images/prototype-1.jpg" width="500" alt="Photo 1 of Example ESP32 Bluetooth Jammer on a Breadboard">

<img src="https://github.com/stuthemoo/ESP32BluetoothJammer/raw/main/Images/prototype-2.jpg" width="500" alt="Photo 2 of Example ESP32 Bluetooth Jammer on a Breadboard">

## Uploading

The code is written for the Arduino IDE and can be uploaded to an ESP32 dev board with the following steps:

1. If Arduino IDE is not installed, download the latest version from the [Arduino website](https://www.arduino.cc/en/software).

2. In Arduino IDE, install `ESP32 board support` from Espressif Systems ([How-to info here](https://docs.espressif.com/projects/arduino-esp32/en/latest/installing.html)).

3. In Arduino IDE, install `RF24 by TMRh20` from the library manager.

4. Connect your ESP32 over USB and select the USB port and select the ESP32 dev board.

5. Open the `BluetoothJammer/BluetoothJammer.imo` file in Arduino IDE and click the upload button.

## Contributing

The code is tested and should work as expected but please open an issue if you find problems. Pull requests with any improvements, updates or suggestions are also welcome.

## Questions

Questions about the code for educational purposes of this project are welcome but please do not ask questions regarding building or using a real life jamming device.

It is illegal to build or use a signal jammer so questions about troubleshooting or using your own device will be deleted without a response.

## License

[GNU General Public License v3.0](https://choosealicense.com/licenses/gpl-3.0/)