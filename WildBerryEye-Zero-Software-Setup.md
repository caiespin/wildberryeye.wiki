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

### Step 5 - First Boot and System Update
Before doing anything else, update the system to make sure all packages are current:
```bash
sudo apt update && sudo apt full-upgrade -y
sudo reboot
```
After the reboot, reconnect via SSH using the same command as before.

### Step 6 - Install Required Packages
Once your Pi is back online, install the libraries WildBerryEye Zero needs to run.
These include Python tools, camera libraries, and the IMX500 SDK.
```bash
sudo apt install -y git build-essential python3-pip python3-venv \
    python3-flask python3-numpy python3-opencv python3-libcamera \
    python3-pil python3-av python3-v4l2 python3-prctl python3-piexif \
    python3-simplejpeg python3-pidng python3-jsonschema python3-libarchive-c \
    python3-tqdm python3-munkres python3-dev libatlas-base-dev libjpeg-dev \
    libcamera-apps libcamera-dev libcap-dev imx500-all imx500-tools
```
When it finishes, your Pi will have everything it needs to communicate with either the AI Camera (IMX500) or the standard V2 camera.

### Step 7 – Install Picamera2
Picamera2 is what controls image capture and video streaming on the Pi.
We’ll install a version already tested with WildBerryEye.
```bash
cd ~
git clone https://github.com/caiespin/picamera2.git
cd picamera2
pip3 install -e . --break-system-packages
cd ~
```
### Step 8 – Clone the WildBerryEye Repository
Now we’ll download the actual WildBerryEye software that runs the web interface and handles image capture.
```bash
cd ~
git config http.postBuffer 524288000
git clone https://github.com/caiespin/wildberryeye.git
cd wildberryeye
```
The backend code that runs on your Pi lives here:
```bash
src/wildberryeyezero/backend/
```

### Step 9 – Choose Your Detection Mode and Prepare Models
WildBerryEye Zero can operate in **two modes**, depending on your hardware and research goal:

- **Object Detection Mode** — uses the **Sony IMX500 AI camera** to run an on-sensor neural network that detects a target species or class in real time.  
- **Motion Detection Mode** — uses lightweight frame differencing on the Pi Zero 2 W itself to detect any movement (compatible with both IMX500 and Pi Camera V2).

Both modes capture time-stamped images for later analysis, but *object detection* provides species-level identification directly in the field, while *motion detection* is ideal for scouting, low-power operation, or gathering training data before model deployment.

---

#### **9a – Research Goal and Workflow**

The long-term goal of WildBerryEye is to enable researchers to **train and deploy custom models** for the specific pollinators or animals they study.  
Our default and demonstration model focuses on **hummingbirds**, but the same workflow applies to any target species.  

This process forms the **WildBerryEye Data Loop**, a sustainable research workflow for adaptive ecological monitoring:

1. **Deploy** a WildBerryEye device in the field using either motion or object detection mode.  
2. **Collect** annotated or raw images of the target species or pollinator.  
3. **Label and Train** a new detection model (YOLOv11 or similar framework).  
4. **Quantize** the model using the Model Compression Toolkit (MCT) for the IMX500 hardware.  
5. **Package** the quantized model into an `.rpk` file using the `imx500-package` tool.  
6. **Deploy and Refine** the model on the device to evaluate performance.  

This **collect → train → refine** cycle allows continuous improvement without hardware changes.

---

#### **9b – Preparing Models for Deployment**

If you’re using an IMX500 camera, you’ll need a model package (`.rpk`) and a label file (`labels.txt`).  
You can begin with our provided hummingbird or person models, or later replace them with your own.

1. **Navigate to the model directory:**
   ```bash
   cd ~/wildberryeye/src/wildberryeyezero/backend/models
   ```

2. **Default Hummingbird Model**  
   Demonstrates the ecological monitoring workflow.
   ```bash
   wget https://github.com/caiespin/wildberryeye/releases/download/v1.0.0/best_imx_model.zip
   unzip best_imx_model.zip "content/runs/detect/train/weights/best_imx_model/*" -d .
   mv content/runs/detect/train/weights/best_imx_model/* ./
   rm -rf content
   ```

3. **Person Model (for lab testing)**  
   A smaller YOLOv11n model for demonstrations and debugging indoors.
   ```bash
   wget https://github.com/caiespin/wildberryeye/releases/download/v1.0.1/yolo11n_imx_model.zip
   unzip yolo11n_imx_model.zip "content/yolo11n_imx_model/*" -d .
   mv content/yolo11n_imx_model/* ./
   rm -rf content
   ```

4. **Verify the model files:**  
   Once the download or export finishes, confirm that both the model package and the label file are present:
   ```bash
   ls best_imx_model.rpk labels.txt
   ```
   The file **labels.txt** defines what your detector can recognize.  
   It should list the **class names used during training**, one per line and in the **same order** the model expects.  
   For example:
   ```text
   hummingbird
   ```
   *(for the default single-class model)*
   or
   ```text
   hummingbird
   bee
   butterfly
   ```
   *(if you trained a multi-species detector)*
   > **Tip:** Make sure the spelling and order match your training configuration exactly.  
   > Mismatched labels will cause incorrect detections even if the model loads correctly.

> **Note:** If you’re using motion detection mode, you can skip this section — no model file is needed.

---

#### **9c – Loading Your Own Model**

Once you have trained and quantized your own detector model:

1. Export it to an IMX-compatible `.rpk` package using:
   ```bash
   imx500-package -i packerOut.zip -o .
   mv network.rpk best_imx_model.rpk
   ```
2. Copy the new model to your device’s `models/` directory.  
3. Update `labels.txt` to match the new class names used during training.

> **Note:** During startup, the backend automatically loads `best_imx_model.rpk`.  
> To switch models, simply overwrite this file and restart the WildBerryEye service.

---

#### **9d – Motion Detection Mode**

If you’re running **motion detection**, the system records every motion event automatically.  
This data can later be labeled to train new detection models, forming the foundation of your own **train → deploy → refine** workflow.

---

This step bridges the lab and the field — once you have a working base model, you can continuously improve it by gathering real data, refining detection accuracy, and re-deploying your updates.

### Step 10 – Run WildBerryEye Zero for the First Time
You’re now ready to launch the program manually to make sure everything works.
1. Navigate to the backend folder:
   ```bash
   cd ~/wildberryeye/src/wildberryeyezero/backend
   ```
2. Start the application using one of the following commands:
   **For object detection (IMX500 only):**
   ```bash
   python3 app.py --mode object
   ```
   **For motion detection (any camera):**
   ```bash
   python3 app.py --mode motion
   ```
   If you’d like to also save unannotated (raw) frames, simply add the flag:
   ```bash
   --save-raw
   ```
3. Once it starts, open a web browser on your computer and go to:
   ```bash
   http://<pi-ip>:5000
   ```
   You should see the WildBerryEye web interface load.
   If it doesn’t, double-check your IP address or make sure the Pi and your computer are on the same Wi-Fi network.

### Step 11 – Set Up WildBerryEye as a Service
Right now, you’re running the software manually.
Let’s make it start automatically whenever the Pi boots.
1. Make the service installer executable:
   ```bash
   cd ~/wildberryeye
   chmod +x setup/setup_flask_service.sh
   ```
2. Run it to create a system service:
   ```bash
   # Object detection mode
   sudo setup/setup_flask_service.sh wildberryeye ~/wildberryeye/src/wildberryeyezero/backend object

   # Motion detection mode
   sudo setup/setup_flask_service.sh wildberryeye ~/wildberryeye/src/wildberryeyezero/backend motion
   ```
3. Check the service:
   ```bash
   sudo systemctl status wildberryeye
   ```
4. To view live logs:
   ```bash
   sudo journalctl -u wildberryeye -f
   ```
   Now WildBerryEye will automatically start every time the Pi powers up.

### Step 12 – Switch Between Modes Later (On the Same Device)
If you’d like to change from motion to object detection (or the other way around) later:
1. Open the service file:
   ```bash
   sudo nano /etc/systemd/system/wildberryeye.service
   ```
2. Find the line that starts with:
   ```bash
   ExecStart=/usr/bin/python3 /home/eye/wildberryeye/src/wildberryeyezero/backend/app.py --mode motion
   ```
3. Replace motion with object (or vice versa), then save and exit.
4. Reload and restart:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl restart wildberryeye
   ```