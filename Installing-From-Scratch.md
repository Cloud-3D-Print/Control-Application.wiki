_Warning: Installing from scratch will format the MicroSD card and erase all data on it, ensure that it is a new or unused SD card that you are fine with erasing_ 

For new users, follow the steps below to setup your Raspberry Pi with the Cloud 3D Print Application using the Raspberry Pi Imager

To uninstall any old or previous versions of Cloud 3D Print, run the following command
```
curl https://raw.githubusercontent.com/mech-soluitons-ltd/Control-Application/dev/uninstall.sh -o uninstall.sh && chmod +x uninstall.sh && ./uninstall.sh && rm uninstall.sh
```

# Flash the Raspberry Pi Image
### 1. Download the Raspberry Pi Image

[<img src="https://www.pngplay.com/wp-content/uploads/1/Download-PNG-Free-Commercial-Use-Image.png" width=30% height=30%>](https://c3p-production.s3.ca-central-1.amazonaws.com/controlPanel/Cloud3DPrint_Control_Panel_App.zip)

### 2. Download and Install the [Raspberry Pi Imager](https://www.raspberrypi.org/software/)

![](https://i.imgur.com/Sd9w21d.gif)

### 3. Open the Pi Imager Tool, choose OS, scroll down and select custom, then use the image you have just downloaded

![](https://i.imgur.com/9odKYwp.gif)

### 4. Choose storage and select the MicroSD card

![](https://i.imgur.com/WIZpO09.gif)

### 5. Press **ctrl**+**shift**+**x** to open up the advanced configuration
- Optionally set a hostname if you wish or use default `raspberrypi`
- Enable SSH and set password to `raspberry`
- Scroll down and configure wifi, enter in your SSID and Password as well as set it to the according country

![](https://i.imgur.com/QOG56Uo.gif)

### 6. Press write and wait for it to finish uploading to the MicroSD card. This may take a while, go grab a coffee or tea.

![](https://i.imgur.com/Z8zptzm.gif)

### 7. Once its done, take out the microSD and plug it into your Raspberry Pi and wait a few minutes for it to boot.

### 8. That's it! Enter your Pi's IP Address in a browser and complete the setup.