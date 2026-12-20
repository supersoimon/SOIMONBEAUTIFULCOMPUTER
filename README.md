# SOIMONBEAUTIFULCOMPUTER
Soimonbeautifulcomputer (SBC), is a single-board computer based off of the Allwinner H3 chip, with 4gbit RAM and USB-C, Ethernet, and USB-A connectivity. <br>
<img width="382" height="275" alt="Screenshot 2026-11-27 150641" src="https://github.com/user-attachments/assets/1f6481ff-ee54-41a2-8d79-0d730357ef7a" />

# Inspiration
I got inspiration for this after seeing a ton of cyber-techdecks on Instagram, and thought something like this, a single-board computer which I can travel with could be really cool. From that, I started looking at past designs, got even more invested in this project.

# Design Choices
Several large design choices were made. <br>
First, the choice to have 4gbit RAM. After trying to wire 2 RAM chips, I deicded that it was too hard, and that wiring one would be signficicantly easier. Then, after looking at the avaiable DDR3 ram listings, finding a single 8gbit chip was super expensive, thus I chose to use a 4gbit chip, which was significantly ($40 USD) cheaper. <br>
Second, the choice to use USB-A connectivity instead of USB-C. This one was a lot simpler, but because lots of devices (mouses, etc) use USB-A connections, then having a double stacked USB-A connector would be easier to wire than two seperate USB-C connectors. <br>
Third, the choice to run a 6 layer board. When looking at open-source designs, many of them use 4 layer boards which are a lot cheaper. However, I did not (nor do) have the expertise to wire everything on 4 layers, thus I went for a 6 layer board. <br>
I also made the PCB an interesting design (not a square), because I've got a really cool case idea for it, if I choose to bring it around.
# PCB
The PCB is simple ish? It's got a H3 Allwinner chip, a Micron 4gbit DDR3 memory stick, lots of receptacles (2 USB-A, 1 USB-A, 1 HDMI, 1 Ethernet, 1 MicroSD), a bunch of capacitors, and a 32.678kHz and 24MHz clock. It's a 6 layer board, with capacitor sizes ranging from 0201 to 1005, which all serve various purposes. It's got a 1.1V, a 1.2V, a 3.3V and a 5V rail, with two ground planes on layers 2 and 5.
<img width="600" height="670" alt="image" src="https://github.com/user-attachments/assets/39e0e0bf-9bbe-4efd-852f-3d6ad2921ce9" />

<img width="552" height="364" alt="Screenshot 2026-11-23 124027" src="https://github.com/user-attachments/assets/32d4675e-efa1-48c7-ba30-0a9629801f47" />
<img width="550" height="304" alt="Screenshot 2026-11-23 124045" src="https://github.com/user-attachments/assets/49f401f9-2814-4bdc-80d6-f1a84609bcef" />

# Ordering the PCB
When ordering the PCB on JLCPCB, 0.2/0.3mm vias must be selected, alongside standard PCBA.
# Running the Board
This is pretty simple, as the board does not have an external power switch. To turn it on, connect a power-supplying device to the USB-C receptacle, and then the whole board will start up. To get it to display video output, connect the HDMI to a monitor, and to get it to connect to the internet, attach a ethernet port into the ethernet receptacle.
