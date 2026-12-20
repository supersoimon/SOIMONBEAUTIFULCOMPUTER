---
title: "H3 Single Board Computer"
github: ""
description: "A single-board computer based off of a H3 Allwinner Chip with DDR3 RAM."
created_at: "2026-11-23"
total_time: "69h 48m"
---

# November 23, 2026: Finished PCB Schematic and Routing (not troubleshooted yet)

FIRST JOURNAL! 
Didn't orignally do this for Fabricate, so it's going to have a bunch of hours :)

Finished the PCB Schematic, decided on two USB-A ports, a Ethernet port, a HDMI port, and a USB-C port for power. Also chose to only use one DDR3 chip (8 gbit). 

![](https://fabricate.hackclub-assets.com/71e5832399b1573ca956b0eaebc72e85f94403f386252f405832ee1c0a03678a/image-png/image.png)

Also finished the first wave of PCB routing! This was when I decided to switch from 2 DDR3 chips to one, as it made the routing substantially easier. It doesn't look the nicest, but I've got a cool idea for a case to put it in :)
I'm now revising it, going through and finding issues, and should have it done for shipping soon!
![](https://fabricate.hackclub-assets.com/7a9cd134859c4a392294f41743315c9fd40a79c783fd46f0af5048f183b0419b/image-png/image.png)
![](https://fabricate.hackclub-assets.com/786c5d4482aa5d6560c0e735f57cc3b2d0588cd7d37fb190b5f2d2352ac8dfd1/image-png/image.png)

**Total time spent: 24h**

# November 23, 2026: FINISHED PCB ROUTING

SECOND JOURNAL, couldn't get all the hours within the first.
Didn't orignally do this for Fabricate, so it's going to have a bunch of hours :)

Finished the PCB Schematic, decided on two USB-A ports, a Ethernet port, a HDMI port, and a USB-C port for power. Also chose to only use one DDR3 chip (8 gbit). 

![](https://fabricate.hackclub-assets.com/71e5832399b1573ca956b0eaebc72e85f94403f386252f405832ee1c0a03678a/image-png/image.png)

Also finished the first wave of PCB routing! This was when I decided to switch from 2 DDR3 chips to one, as it made the routing substantially easier. It doesn't look the nicest, but I've got a cool idea for a case to put it in :)
I'm now revising it, going through and finding issues, and should have it done for shipping soon!
![](https://fabricate.hackclub-assets.com/7a9cd134859c4a392294f41743315c9fd40a79c783fd46f0af5048f183b0419b/image-png/image.png)
![](https://fabricate.hackclub-assets.com/786c5d4482aa5d6560c0e735f57cc3b2d0588cd7d37fb190b5f2d2352ac8dfd1/image-png/image.png)

**Total time spent: 24h**

# November 27, 2026: FINISHED FIXING PCB ERRORS!

Finished fixing all the PCB errors!
When I was wiring my RAM, I was swapping data bits a ton (which is fine I think), but I also swapped it between byte groups, so I had to go through and make sure everything was in the correct grouping. Besides that, I also cleaned up some of my power zones, and added a couple of capacitors for my reset. :) 
![](https://fabricate.hackclub-assets.com/36d1d082fe3c7f0b09c9689a4ebf20f3ba3f4a1042f68218fc7d2f7d4c0a9b35/image-png/image.png)
![](https://fabricate.hackclub-assets.com/7e96451c05fca7eec28eda46fcffb192fe8338c5ec0094d129f789b9859dc9d0/image-png/image.png)
![](https://fabricate.hackclub-assets.com/b2ef6845e3522c2d6668a327c1882f2c02e8f83a13684ba0094147f40585acb7/image-png/image.png)

**Total time spent: 7h 30m**

# December 18, 2026: Finished (finally) PCB routing and schematic after JLCPCB :(

As I've been running everything through JLCPCB, I've noticed some crazy costs, such as vias, and RAM which I cut down on through my PCB. I got my cart down by $100 approximately, and also finished fixing some other things which popped up, such as a misalignment of my USB-C and Ethernet receptacles.
![](https://fabricate.hackclub-assets.com/36ed8b3fa4ead75daf0cf6ca409a92eb79b3162d602b36fb30bc8e6ffc747164/image-png/Screenshot%202026-12-18%20183535.png)

I've also started work on the BOM, it's in a basic form(?) rn, not good enough to go though.

**Total time spent: 7h 30m**

# December 19, 2026: Finished BOM and README

Finished up the BOM and README, wasn't able to get price down too much more, but I found some issues in my component selection, such as choosing inductors that weren't properly rated. After finding those issues, I went through everything again and double and triple checked every component and it's JLCPCB part #, so everything should be good to go!
Besides that, I wrote the README, including how to order it on JLCPCB, what specifications to select, how to start it up, and what it does
![](https://fabricate.hackclub-assets.com/55575b2b9f98f326d3badd8b201aa03c5fb68b90b4031e5ab090bef5495ad833/image-png/image.png)
Finally done the project, now time to submit!

**Total time spent: 6h 48m**
