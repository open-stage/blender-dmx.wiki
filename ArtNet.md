# Art-Net

> :information_source: Art-Net universes are enumerated from 0, so first Art-Net universe is 0

### Enabling Art-Net

Ideally, do not change the IP address settings and leave it at the default 0.0.0.0 .

![image](https://github.com/open-stage/blender-dmx/assets/3680926/813672b7-3516-46bc-bf61-867c01a1649f)

# Using a console on the same computer

When using an Art-Net source on the same computer, you have to make sure to start and enable Art-Net **first** in the BlenderDMX.


### BlenderDMX and QLCplus via Art-Net on the same computer

[QLCplus_BlenderDMX.webm](https://github.com/open-stage/blender-dmx/assets/3680926/17bf5c20-35fe-4e11-8122-0f58e46398e7)

# Connect Blender-DMX to DMX console via Art-Net on the same windows computer

NOTE: The below has not been tested at all, [source](https://norbertrostaing.gitbook.io/blinderkitten/advanced-topics/use-capture-with-blinderkitten).

If the software you use cannot send artnet to 127.0.0.1, you'll have to install a virtual netword card : 

* right click on window start menu icon and select *Device manager*. Device manager window will immediately open (or you may use any other way how to open device manager window)
* click on *Action*, and select *Add legacy hardware*
* click *Next* on welcome screen
* choose "*Install the hardware that i manually select from a list*" and click on *Next*
* scroll down and select *Network adapters* from offered common hardware types and click on *Next*
* select *Microsoft* as the manufacturer, and then select *Microsoft KM-TEST Loopback* adapter card model, click on *Next*
* click on *Next*
* click on *Finish*

Now that your new network adapter is installed, you have to define manually an IP address : 

* Open Control Panel 
* Click “View Network status and tasks” under the “Network and Internet” heading 
* Right click on your adapter and press “Properties”
* Select “Internet Protocol Version 4” from the list and press “Properties” again 
* Manually assign an IP address. We recommend using 10.0.0.1 as IP address and 255.0.0.0 as subnet mask

Now in Blender-DMX you can select your 10.0.0.1 adapter in the DMX - Network - IPv4
