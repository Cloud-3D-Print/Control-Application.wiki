For users with a existing Raspberry Pi already setup, follow the guide below to use the installation script.

To uninstall any old or previous versions of Cloud 3D Print, **SSH** into your PI and run the following command
```
curl https://raw.githubusercontent.com/mech-soluitons-ltd/Control-Application/dev/uninstall.sh -o uninstall.sh && chmod +x uninstall.sh && ./uninstall.sh && rm uninstall.sh
```

# Script Installation Guide
### 1. Open Command Prompt or Terminal

![](https://i.imgur.com/VVMrMAu.gif)

### 2. SSH into your Raspberry Pi by using the `ssh` command followed by pi@ Pi's IP address
```
ssh pi@<your pi IP>
```
![](https://i.imgur.com/lospkMx.gif)

### 3. Download the installation script with the command below
```
curl https://raw.githubusercontent.com/mech-soluitons-ltd/Control-Application/dev/install.sh -o install.sh
```
![](https://i.imgur.com/EN6ldDg.gif)

### 4. Change the permissions on the file (There will be no output, this is normal)
```
chmod +x install.sh
```
![](https://i.imgur.com/JiRKRXQ.gif)

### 5. Run the installation script
```
./install.sh
```
![](https://i.imgur.com/Z606yVj.gif)
***
## Complete
That is all, the Cloud 3D Print application is now installed on your Raspberry Pi, wait a few seconds for it to boot up and visit your Pi IP address on your browser to continue the setup.