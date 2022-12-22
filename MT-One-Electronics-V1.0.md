At the moment, three ESP8266 NodeMCUs are used to capture and process the movements. These should be replaced by ESP32, which would enable communication with the computer via Bluetooth. The design was based on the simplest and most reliable method of registration possible. (more or less)
![20220220_205406](https://user-images.githubusercontent.com/22561089/209233638-88945501-5c38-4295-8281-baf23db151a3.jpg)
(That's one of the ESP's in the sleds, it is receiving the encoder pulses (linear axis) and is reading the magnetic encoder (turn management)
![PGH_0830](https://user-images.githubusercontent.com/22561089/209233863-939bcb19-2b24-48c9-bc13-16b33e3fe4cd.JPG)
That's the receiver ESP, it is connected to the other ESP's over ESP-NOW.
It manages all the movement and sends it to the small XIAO board (over serial). The XIAO board sends the two axis to the computer by emulating a mouse.
(The XIAO board is a nightmare.. Use a RP2040, Leonardo, idk instead)

To the power management:
The Sleds are powered by a 18650 cell. The cell is controlled by a USB-C charge controller which is connected to a voltage booster.
The ESP-Node doesn't work (reliable) with just the Li-ion cell, learned that the hard way.. (Voltage is to low)
Also the charge Board is in a shitty position. Should be in the other sled half. (Everything is secured with hot-glue)
![20220217_004323](https://user-images.githubusercontent.com/22561089/209234612-943c366d-5cac-4159-83df-1564b91844e9.jpg)
