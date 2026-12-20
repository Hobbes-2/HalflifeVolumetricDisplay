Halflife Linear Volumetric Display

This project is for week 4 of Hackclub Half-life; displays. It is a 8x8 matrix attached to a motor that moves it up and down, running off of an Orpheus Pico. I orginally wanted to make this a spinning display, but then I would have had to use slip rings, which I didnt have time to implement (when do i ever).
Im taking some inspiration from this video (https://www.youtube.com/watch?v=KgT20tHpk1g), but adjusting the model a bit. This is a project Id actually really like to iterate and improve upon once i build it once. The hardest part of this project was honestly the CAD, as the dimensions and mechanical works of it had to be somewhat precise.

I didnt really make this for any reason except thinking it was cool, and seeing some youtube videos on it and other kinds of 3D displays. I used Onshape for CAD design, KiCad for the PCB, and a lot of googling to find out what I actually was doing. It works by spinning a brushed motor that rotates two connected arms in a joint fashion, pulling the cap, with the screen embedded in it, up and down. By matching this speed with changing patterns on the LED matrix, it allows the illusion of 3d images on the 2d screen.

Without further adeu, my (definently well made) parts.




Schematic






<img width="975" height="765" alt="Screenshot_20261219_222245" src="https://github.com/user-attachments/assets/060e92ca-af8c-4637-bd62-f57d278de564" />





PCB




<img width="719" height="784" alt="Screenshot_20261219_225412" src="https://github.com/user-attachments/assets/364d21d1-6477-43af-8dfb-f3c0078d3aa0" />



3D




<img width="605" height="542" alt="Screenshot_20261101_134915" src="https://github.com/user-attachments/assets/6baf97a9-f55b-4df7-9a5e-6f94c653e6ed" />






CAD




<img width="949" height="682" alt="Screenshot_20261101_203428" src="https://github.com/user-attachments/assets/bf7e7c11-eed2-4483-9cf1-5b5cfe71498e" />
<img width="1056" height="704" alt="Screenshot_20261101_203501" src="https://github.com/user-attachments/assets/4f1807be-8b0c-42ca-935a-fe55783cf872" />





## Firmware

In order to upload the firmware to this board, you have to plug it in with a USB C cord capable of data transfer, and then follow steps as provided on the Orpheus Pico docs (https://github.com/hackclub/picosdk-helloworld) to run files. This consists of setting up Docker on the Pico, then running a .py file (in this case - its a C file on the guide) with it. Upload main.py and run it, and it should work. (Simple for now)


## General Assembly

This project consists of multiple 3d printed or fabricated parts. To start, take the bottom dish-shaped part and place the PCB inside it, with the USB port on the PCB aligned with the small oval hole on the case. Screw in the board. Next, take the upper base and set on top, with the motor in the circular hole on the side - make sure to feed the wires through the hole from the motor to the board. Next, secure the upper base and attach the arms onto the motor - try to keep the upper one as close to the upper base as possible. Next , attach the top with the post onto the upper arm via the hole provided and set into place. Set your display into the square hole on the top and feed wires down to the pcb. Finally, set the cap on the top and secure. 



## Bill of Materials

| # | Part / Component | Quantity | Price (USD) | Purchase Link |
|---:|---|---:|---:|---|
| 1 | 8x8 Display | 1 | $12.22 | [DigiKey](https://www.digikey.com/en/products/detail/boardoza/B0501V10000175/30278350) |
| 2 | RF5000 Motor | 1 | $11.55 | [DigiKey](https://www.digikey.com/en/products/detail/mabuchi-motor/RF500TB-12560/29784571) |
| 3 | IRLZ44NPBF Transistor | 1 | $1.80 | [DigiKey](https://www.digikey.com/en/products/detail/infineon-technologies/IRLZ44NPBF/811808) |
| 4 | 1N4007 Diode | 1 | $0.14 | [DigiKey](https://www.digikey.com/en/products/detail/diotec-semiconductor/1N4007/18833652) |
| 5 | 220kΩ Resistor | 1 | $0.10 | [DigiKey](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/CF18JT220K/1741641) |
| 6 | 10kΩ Resistor | 1 | $0.10 | [DigiKey](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/CF18JT10K0/1741566) |
| 7 | 330Ω Resistor | 1 | $0.10 | [DigiKey](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/CF14JT330R/1741399) |
| 8 | 74AHCT125 Logic IC | 1 | $0.95 | [DigiKey](https://www.digikey.com/en/products/detail/texas-instruments/SN74AHCT125N/375798) |
| 9 | 100nF Capacitor | 1 | $0.11 | [DigiKey](https://www.digikey.com/en/products/detail/murata-electronics/GRM033R60J104KE19D/702433) |
| 10 | Raspberry Pi Pico | 1 | $5.00 | [Adafruit](https://www.adafruit.com/product/5525) |
| 11 | Terminal Connectors | 2 | $1.06 | [DigiKey](https://www.digikey.com/en/products/detail/same-sky-formerly-cui-devices/TB007-508-02BE/10064127) |
| 12 | PCB | 1 | $11.43 | [JLCPCB](https://cart.jlcpcb.com/shopcart/cart/) |
| 13 | CAD / 3D Printing | 1 | $6.00 | [PrintLegion](https://printlegion.hackclub.com/printers) |
| 14 | Screws | 100 | $4.92 | [DigiKey](https://www.digikey.com/en/products/detail/bfirst-industrial/MPMS-003-0005-PH/274953) |

### Cost Summary

**Total Project Cost: $55.48 USD (tax excluded).**


! Formatted with AI
Not all parts were bought for this project - some I already had
