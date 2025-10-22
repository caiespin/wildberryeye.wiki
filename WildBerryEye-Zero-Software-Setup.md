## Required Materials
* [Raspberry Pi Imager] (https://www.raspberrypi.com/software/)
* Being on the same wifi network during setup

## Setup Steps
### Step 1 - Install the OS
1. Remove the micro SD card from the raspberry pi
2. Insert it into your computer, you may need an adapter depending on your computer
3. Install the OS: Raspberry Pi OS Lite (64 bit) because we don't need a GUI and are doing a headless set up. You should have something that looks like this:
<img width="1225" height="745" alt="Screenshot 2025-10-17 at 4 30 34 PM" src="https://github.com/user-attachments/assets/68b86474-fcf7-4479-a345-8fbcccf5a97e" />

4. Configure the settings under general as follows: (We recommend you screen shot this window showing the passwords so future steps are easier)
<img width="535" height="651" alt="Screenshot 2025-10-17 at 4 33 56 PM" src="https://github.com/user-attachments/assets/1f971f0c-5adf-4aa4-ac52-9cf71c0ea405" />

5. Configure the settings under services to "enable SSH" since we are doing a headless setup
<img width="538" height="241" alt="Screenshot 2025-10-17 at 4 35 03 PM" src="https://github.com/user-attachments/assets/e2088bda-e913-473b-bdfb-33dc1f300d77" />

6. The rest of the settings don't matter... so write to the SD card!

7. Once complete, insert the SD card back into the wildberry eye device.

8. If charged turn on the device, otherwise plug into power. Below is a reminder of what ports do what:

![Pi Zero Outline](https://github.com/user-attachments/assets/a301f73f-bd61-421a-82a9-cccc2798e146)

### Step 2 - Find the Pi's IP Address
1. On your personal computer device, connect to the same wireless LAN (wifi) you configured your wildberry eye device to connect to.

2. On your computer terminal, type: $ route -n get default

3. The IP address following “gateway” is the routers IP address
<img width="568" height="144" alt="Screenshot 2025-10-22 at 11 41 55 AM" src="https://github.com/user-attachments/assets/c6dea123-fa9b-4c43-82d0-5a67aeeb161a" />

4. If you type that IP address into google, it will take you to the routers website that will prompt you for username (root) and a password that you have set (probably the same as your wifi password). On this website you can see 1) what devices are connected to that router (typically under Active DHCP Leases) and 2) their IP addresses. Find the wildberry01 device and take note of its IP address. 

### Step 3 - Connect to the Pi with SSH
1. Open a terminal window and type in 'ssh <username>@<hostname>.local' In this case: `eye@wildberryeye01.local`

2. Continue with yes until prompted for the password. Use the password you set in step 1.4

3. Now you are connected and should see a screen like this!
<img width="720" height="179" alt="Screenshot 2025-10-22 at 12 16 17 PM" src="https://github.com/user-attachments/assets/665406db-1925-4479-83de-8e3d9f4121a0" />


### Step 4 - Cloning this repo onto the pi
1. Follow this [set up guide](https://github.com/caiespin/wildberryeye/tree/main/setup).  


