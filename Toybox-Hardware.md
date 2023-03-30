The Toybox platform appears to be based off of this printer:

https://createbot.net/products/super-mini-ID28.html

This is the Ningbo Createbot Technology Co., Ltd Createbot Super Mini.

I found this site based off of strings stored within the firmware of the Toybox WiFi Module.  The
referenced URL in that firmware was for the Createbot Mini, not the Super Mini.  What it appears
is that the Toybox is a custom merge of the Createbot Super Mini with the Createbot Mini WiFi module.

The main motor controller for the Toybox is a customized MKS Robin Mini platform, but it's specific to the 
Toybox function.  It has soldered A4988 stepper drivers and an additional EEPROM chip for setting storage.
It uses a 2.4-inch TFT LCD, which is pin-compatible with at least the MKS Robin Nano v1.2 boards and possibly
some of the other older MKS Robin designs.

The WiFi module consists of a ESP12F wifi/microcontroller with custom firmware which performs the connection
to the Toybox webservices.  There is an integration of the printer firmware and the wifi module, so if the
wifi module is disconnected, the printer will not come completely online.

Stepper motors appear to be NEMA 14 for the X and Y axis.  Z-axis motor is unknown currently as it's buried inside,
but appears to be the same.  It's 35mmx35mmx26mm.  Unknown shaft or belt/pully pitch.

The extruder is custom designed for this unit.  The filament guide mounts directly to the extruder stepper motor,
as does the heatsink for the hotend/heatbreak.

Nozzles are V6 type M6-threaded and can be removed after heating the hotend.  Hot end is custom and not as wide as most.

The Heatbreak is 6mm diameter with M6 threads for the hotend.  It appears to be smooth-bore, but is difficult to remove.
There is a set screw on the side of the heatsink holding it in.

Power supply is 24V 5.5mmx2.5mm barrel connector at around 3A.

The mainboard supports a heated bed, but none appear to exist at the ~90mmx90mm bed size.
