# Sunrise lamp

![Exploded view](docs/exploded-front.jpg)

A bright wall lamp for my bedroom. It fades in slowly in the morning to wake me up, and the same board opens my window at night when the air gets bad.

**Not built yet.** The board is ready to order and I'm collecting the parts. All the pictures here are renders. Until I've tested one, don't copy this as it is.

## Why I'm making this

I live in Estonia. In December the sun is up for about six hours a day, so on school days I wake up when it's still completely dark. I wanted a lamp that gets bright slowly, like a real sunrise, and that is bright enough to be useful at my desk afterwards.

The other problem is air. If the window stays shut all night, the CO2 in my room climbs. If it stays open all night, the room is cold in the morning. So I want the window to open by itself when it's needed and close early enough for the room to warm up before I have to get up.

At first these were two separate devices, each with its own box. Then I noticed that the window never moves while the lamp is on, so they could share one power supply and one ESP32. Now it's all on one board behind the lamp.

## What a night looks like

1. I go to sleep and the lamp is off.
2. The sensor measures CO2, temperature and humidity. When the air gets bad, a motor tilts the window open.
3. Before I have to wake up, the window closes and the room warms up.
4. The lamp starts at about 1 % and gets brighter until it's fully on.

There's also a metal button on the bottom of the lamp that opens and closes the window by hand.

This is the plan. The firmware isn't written yet.

## What's inside

![Lamp](docs/lamp.jpg)

The lit area is 440 x 330 mm and the lamp is about 5 cm thick. It hangs on a normal monitor arm. The goal is around 10,000 lux at 50 cm.

From front to back:

- 4 mm satin acrylic diffuser (Plexiglas Satinice)
- frame from 40 x 20 mm aluminium tube, with 3D printed end caps
- 10 Bridgelux LED strips, 5000 K. I used ten so the light wouldn't look striped.
- 1.5 mm aluminium plate that everything is screwed to. It also cools the strips.
- thermal pad and the board
- monitor arm

![Exploded view from the back](docs/exploded-back.jpg)

The back stays open. I like seeing the cables.

![Back of the lamp](docs/back.jpg)

The four cables at the bottom are 24 V power, the window motor, Ethernet and the air sensor. The sensor hangs on its own cable so the heat of the lamp doesn't mess up the readings.

## Board

![Board](docs/board-view.png)

100 x 100 mm, 2 layers, KiCad 10. The schematic is also in [docs/schematic.pdf](docs/schematic.pdf).

- ESP32-S3
- W5500 Ethernet module (USR-ES1). Everything is wired, no Wi-Fi.
- 10 LED channels, each switched and fused separately
- XL4015 makes the strip voltage from 24 V
- DRV8870 for the window motor, limited to about 2 A
- SCD40 air sensor on a cable
- overheat and overcurrent shutdown that works without firmware

JLCPCB solders the small parts, 223 per board. The bigger through-hole ones I'll solder myself, they are in `fabrication/hand-soldered.csv`.

![Top side of the board](docs/board-top.png)

## Files

- `kicad/` schematic, board and libraries
- `fabrication/` gerbers, parts list and placement file for JLCPCB
- `docs/` pictures and the schematic as a PDF

## To do

- [ ] order boards
- [ ] firmware
- [ ] build the frame
- [ ] measure light and temperatures
- [ ] CO2 graphs with and without the window
- [ ] real photos

## Careful with

- The board gets warm and carries up to 5 A. It needs a thermal pad and insulation against the metal back plate.
- The hardware shutdown doesn't catch every fault. The firmware also has to turn the light off if the current is too high, the strip voltage goes over 22.5 V, or a temperature sensor comes loose.
- Use a proper certified 24 V 5 A power supply.

## License

CERN-OHL-S-2.0: build and change it freely, but share your changes too.
