# Finding Your IP Address

Here are a few ways you can locate your IP Address

#### <u>HDMI</u>

If you have a HDMI cable connected to your Raspberry Pi, you can simply login with the default username `pi` and password `raspberry` then type in `ifconfig`. 

- If you are using ethernet look for the IP under `ETH0`

- If you are using WiFi look for the IP in `WLAN0`. 

- Multiple entries can show if you are connected to both Wifi and Ethernet, take whichever you prefer.

- It usually starts with `192.168.x.xx`

![ifconfig](https://i.imgur.com/I4WEcDo.png)

#### <u>Ping</u>

If you only have one Raspberry Pi on the network, you could simply ping the Raspberry Pi with your computer.

The default hostname that you ping will be `raspberrypi.local`, if you flash the Cloud3DPrint image or the Raspbian Image, it will use the default hostname. You can also set the hostname before flashing in the Raspberry Pi Imager by pressing `ctrl+shift+x` to open up advanced config.

1. Open start menu and type `cmd` to open a command prompt

2. Type `ping raspberrypi.local` and look for the IP address like shown below. Keep this for later use.

   ![ping pi](https://i.imgur.com/HQgbjMQ.png)

If you get a long string with colons (e.g. fd41:ed98:25f7:7596:23d4) then add a `-4` at the end of the command. This will only work on Windows.
```
ping raspberrypi.local -4
```

#### <u>Alternative Methods</u>

If you can't connect your Pi to a screen with HDMI you will need to have access to your router or a computer to run a few commands to determine your Raspberry Pi IP address.

You can check out the guide below for various methods to determine your Pi's IP address without connecting to a screen.

[How to Find your IP Address](https://www.raspberrypi.org/documentation/computers/remote-access.html#ip-address)

#### <u>Router</u>

If you have access to your router, you can find your IP by looking at the devices on the router.

1. Open start menu and type `cmd` to open a command prompt
2. Type `ipconfig` and look for the address in Default Gateway, here it is `192.168.0.1`
> If you are on mac, open up spotlight with `cmd+space` and type in `Terminal`, then type in `route -n get default`

Windows Command Prompt

![cmd](https://i.imgur.com/gzTVG2a.png)

Mac Terminal

![terminal](https://i.imgur.com/mrtKIvz.png)

3. Go to this address in a browser

![router page](https://i.imgur.com/4O8Myof.png)

4. Login to your router (The default login for most routers is `username: admin`  `password: admin`  but this can vary, check your modem/router box or instruction manuals if needed)

![router login](https://i.imgur.com/XY4OfUF.png)

5. Look for the raspberry pi in the network devices, try to navigate around to find it. If not, consult a user manual for your router.

   ![network tab](https://i.imgur.com/sAw3HJ0.png)

   ![client list](https://i.imgur.com/izYfwRQ.png)

   We have identified the pi using `192.168.0.100` on the network, we will keep this for later use.

#### Apps
There are a few mobile apps that you can download to help you locate your IP Address

#### Android

[WiFiman](https://play.google.com/store/apps/details?id=com.ubnt.usurvey&hl=en_CA&gl=US)

Go to 'Discovery' tab
- Look for devices named Raspberry Pi

![](https://i.imgur.com/Ywvl2Kg.jpg)

#### iOS

[Net Analyzer](https://apps.apple.com/us/app/network-analyzer/id562315041)

Go to 'LAN' tab
- Look for devices named Raspberry Pi

![](https://i.imgur.com/xu20J2N.jpg)

Other apps that perform similar functions will work as well. Note that iOS has some restrictions as it cannot scan for MAC address, WiFiman will not work on iOS since it will show up as 'Generic' instead of 'Raspberry Pi'

 


