The printer controller is a modified MKS Robin Mini board, with some custom modifications for the main fan connector.
It is running a modified MKS Robin firmware which is not based off the Marlin code-base.  Makerbase (MKS) has a github
but the older Mini firmware is only available as binary files.  There is a similar codebase for the MKS Robin Nano v1.2
which appears to be similar and could be the basis, but says it requires some custom build environment/software.

Fans operate at 24V.

WiFi connectivity is not via the built-in MKS WiFi module headers but via as 4-pin serial connection which provides power
to the module.  

The older printer firmware is configured via a flat text file in a very specific format.

I have 2 different Toybox units with the power button in the front, and both have slightly different boards.  A used one
I bought for parts has a STM32F103VET6 microcontrolller.  My older one uses a GD32F103VET6 microcontroller (which is a
clone of the first).  My best guess why they switched was the legality of using the STM32 libraries on the clone hardware
along with some potential existing of compatibility issues with the clones.  My older toybox runs fine, though.

Paring the printer to the Toybox site appears to be a custom WebSocket implementation that is coded into the printer firmware
and requires modified code on the wifi module as a pair.  You can't just replace the wifi module with a MKS-WIFI board
and expect it to work, as there is some cross communication occurring.

The WiFi serial connection uses a special MKS serial protocol, which allows for higher speed transmission from the wifi card to the
printer.  See the WiFi Module page for some info.