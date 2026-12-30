# Sunrise lamp

A bright wall lamp for my bedroom. It fades in slowly in the morning, and the same board opens my window at night when the CO2 gets high.

**Not built yet.** I'm about to order the first boards. Until I've tested one, don't copy this as it is.

![Lamp](docs/lamp-render.jpg)

*Render. Real photos when it exists.*

## Goals

- around 10,000 lux at 50 cm
- sunrise from about 1 % brightness
- open and close the window by CO2, temperature and humidity
- wired Ethernet, no Wi-Fi
- one button for the window

## Board

![Board](docs/board-view.png)

100 x 100 mm, 2 layers, KiCad 10.

- ESP32-S3
- W5500 Ethernet module (USR-ES1)
- 10 LED strips, each switched and fused separately
- XL4015 makes the strip voltage from 24 V
- DRV8870 for the window motor, limited to about 2 A
- overheat and overcurrent shutdown that works without firmware

JLCPCB solders the small parts. The bigger through-hole ones are in `fabrication/hand-soldered.csv`.

## To do

- [ ] order boards
- [ ] firmware
- [ ] measure light and temperatures
- [ ] photos

## Careful with

- The board gets warm and carries up to 5 A. It needs a thermal pad and insulation against the metal back plate.
- The hardware shutdown doesn't catch every fault. The firmware also has to turn the light off if the current is too high, the strip voltage goes over 22.5 V, or a temperature sensor comes loose.
- Use a proper certified 24 V 5 A power supply.

## License

CERN-OHL-S-2.0: build and change it freely, but share your changes too.
