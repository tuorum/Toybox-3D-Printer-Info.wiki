The WiFi module in the Toybox is a circuit board containing a ESP12F 2.4GHz WiFi module and micro antenna,
a MicroSD card slot, a 4-pin connector for the power LED and switch, and a 4-pin serial connector to go
to the printer controller.

The firmware contains the basic WiFi code which initially creates the Toybox SSID in access-point mode.  This
is directly controlled from the firmware on the printer controller, which is why when you click the "gear" icon
on the touch-screen, it will reset the board into access-point mode.  The firmware also has the code
to communicate to the Toybox websocket services, which are used to authenticate to the Toybox servers
and monitor the site for print jobs.

The SD card on the module is used as a straight g-code cache, and are not written as a filesystem but as
a raw device.  The card may show partitions, but the actual contents are not in a partition but offset to 
0xc800 into the device.  The module that came with my units have a 128MB SD card, which should
be more than enough for most print requests.

During startup, the wifi module attempts to connect to Toybox and negotiate a WebSocket connection.  This
connection is then monitored continuously and refreshed to receive print job notifications from the Toybox
servers.  This communication also relays print progress from the printer back to the Toybox servers to
update the Toybox website for the job status.

The power button is more of a job cancel button, as it will cancel any running jobs and the wifi module
will notify the Toybox website of the cancelation.  The power button is also ringed by LEDs which blink
during boot up to indicate wifi connection being established (or access point being setup) and the 
connection back to the Toybox servers being setup.

Both the WiFi module and the printer can be flashed from the Toybox servers.  There is a request to check
for a firmware update when the module is powered on.  It is unknown what this update contains, as the several
times the traffic was monitored it was pointing to a URL which did not exist.

An extensive packet capture was made of the traffic and some of the WebSocket work is being documented.  I
have some concerns in what is being pulled and how it appears to operate so I will not be releasing that 
information at this time.

