These [https://www.youtube.com/watch?v=43SdIPRpT-c remote control wireless massage eggs] are somewhat ubiquitous as sex toys that come in minor variations, they are sold around the internet and in local sex shops. We sold over 50 at camp for the bulk price plus shipping expenses, but are now out of the sex toy retail business until further notice.
If you would like to order your own, the cheapest single item deals appear to be at AliExpress for about 2.50 Euro per set. Beware of sellers with low feedback scores and look out for sales.

These seem legit:
* [http://www.aliexpress.com/item/2015-Purple-68-Speed-Wireless-Remote-Control-Egg-and-Bullet-Vibrator-Adult-Sexy-Sex-Toy-Products/32351469436.html]
* [http://www.aliexpress.com/item/2015-Colorful-Portable-Wireless-Waterproof-MP3-Vibrators-Remote-Control-Women-Body-Massager-Vibrator-Sex-Toys-Audlt/32337040189.html]
* [http://www.aliexpress.com/item/New60-Speeds-Waterproof-Remote-Control-Vibrating-Egg-Wireless-Femal-Vibrator-Adult-Sex-Toys-For-Woman-Sex/2033455701.html]

As you can see there are variations in features and design, but the eggs are mechanically and electronically the same as far as we know. The number of vibration patterns is defined by the software.

===Radio protocol===
The radios are tuned to 433.92 MHz, the modulation is simply ASK/OOK (amplitude modulation) and the data rate is 600 baud.
There are three commands on the remote, encoded with Non-Return-to-Zero (NRZ) or 'raw' coding.
The commands are as follows (highest, leftmost bit transmitted first):

  Command prefix: 0xf1145
  Step up/on:     either 0x511115 or 0x454511 or 0x514451
  Step down:      either 0x444455 or 0x515511 or 0x151445 or 0x445151
  Max power/off:  either 0x544445 or 0x551111

The commands are normally transmitted 8 times with an interval of 0.72 ms (720 us) to account for bad reception, and for the next same button press an alternate command code will be sent.

===Hardware analysis===

[[File:Wireless_massage_egg_pcb.jpg|thumb |alt=Wireless massage egg PCB|The PCB inside the egg]]

Disassembly of the egg is fairly easy, once you've carefully removed and slid down the rubber plug that keeps the antenna wire water proofed (otherwise you might snap it off, which is also not a big deal). It's probably easiest for later re-assembly if you don't take it off the wire completely. Once you have enough of the wire cleared and moving freely, you can simply slide the battery/motor enclosure out of the egg part and access the tiny PCB on top.
The pinning of the MCU in the little SOIC-8-N package is as follows:

     VCC 1  8 GND
  UHF IN 2  7 GND
 PWM OUT 3  6 GND
     GND 4  5 GND

We think, purely by making an educated guess from how the MCU is wired, the chip might be a [http://www.microchip.com/wwwproducts/Devices.aspx?product=PIC12F675 PIC12F675].
Any help with dumping or reflashing of these chips would be greatly appreciated. We are not sure how they are programmed in-circuit yet.

===Software===
Is now all hosted at [https://github.com/teledildonics/wireless_massage_egg], including a GRC sketch that will work with the hackRF/rad1o badge.
