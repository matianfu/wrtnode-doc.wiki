# UART0 Console

Solder Pin Header on JP6

# Reset

Populate R33 with jumer resistor or short it with tin ball directly.

Solder Pin Header on JP1. 2x2 is enough, on pin 9, 10, 11, 12. Pin 11 is MT7620N reset and Pin 10 is Ground. Using Dupont cable short Pin 10 and 11 for holding reset signal low, preventing MT7620N from booting.

# Flash Programming

If you have no need to modify Firmware through external tool or chip, you don't need these tools and procedures. Stay happy with OpenWRT system upgrade framework. It's safe and much easier.

DreamPro 3 (Flash Programming Tool)

https://item.taobao.com/item.htm?id=35786849222

Fixure (for clamping flash chip soldered on board)

https://item.taobao.com/item.htm?id=19345119855

DreamPro 3 Software Download

Official web page:
http://www.dream-e.com/Pshow.asp?Pid=43

Software download link for DreamPro 3 is listed at the page bottom.

http://pan.baidu.com/s/1hqzVJjI

The software requires windows operating system. I use a 32-bit Windows 7 Virtualbox guest on Ubuntu host, it works flawlessly.

# Flashing setup

There are two problems for flashing. 

First, Dream Pro 3 does NOT provide enough power to flash the chip on board. If you connect Dreaming Pro 3 to flash chip, leaving WRTNode unpowered. You can read the chip successfully, but erasing, flashing, and verification will fail.

Second, if the wrtnode is powered through USB when flashing, wrtnode will boot up and start running. The Dream Pro 3 won't work. Also, both wrtnode and DP3 are in danger of damage, since some SPI output signals are connected directly.

The solution to the second problem is holding MT7620N RESET signal low to prevent the chip from running. That is why we populate or short R33. 

Keep in mind:

**Keep JP1 pin 10 and 11 short before connecting DP3 to flash chip. **

**Disconnect DP3 before unshort JP1 pin 10 and 11 when you want to run the newly flashed firmware.**





