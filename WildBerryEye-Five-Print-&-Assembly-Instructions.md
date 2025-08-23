# Printing Instructions

## Components

### PLA Filament
* [Top enclosure](https://github.com/caiespin/wildberryeye/blob/main/hardware/WildBerryEyeFive/step/Top%20Enclosure%20(Snap%20Latch).step)
* [Lower Enclosure](https://github.com/caiespin/wildberryeye/blob/main/hardware/WildBerryEyeFive/step/Lower%20Enclosure%20(Snap%20Latch).step)
* [Electronics Spacer Insert](https://github.com/caiespin/wildberryeye/blob/main/hardware/WildBerryEyeFive/step/Spacer%20Insert.step)
* [Hinge](https://github.com/caiespin/wildberryeye/blob/main/hardware/WildBerryEyeFive/step/Hinge.step) - x2
* [Snap Latch](https://github.com/caiespin/wildberryeye/blob/main/hardware/WildBerryEyeFive/step/Snap%20Latch.step) - x2
* [Button](https://github.com/caiespin/wildberryeye/blob/main/hardware/WildBerryEyeFive/step/Button.step)

### 95A TPU Filament
* [Camera Gasket](https://github.com/caiespin/wildberryeye/blob/main/hardware/WildBerryEyeFive/step/Camera%20Gasket.step)
* [Latch Gasket](https://github.com/caiespin/wildberryeye/blob/main/hardware/WildBerryEyeFive/step/Latch%20Gasket%201.step)
* [Port Plug](https://github.com/caiespin/wildberryeye/blob/main/hardware/WildBerryEyeFive/step/Port%20Plug.step)


## Print Settings

### PLA Components
* Infill: 15%
* Perimeters/Walls: 3
* Supports: organic/tree, on build plate only


### 95A TPU Components
TPU is tricky to print with due to its softness, these conditions resulted in successful prints during testing:
* Dry filament at 40 - 65 degrees for a few hours before printing

Slicer Settings
* Max Print Speed: 150 mm/s
* Max Volumetric Speed: 2mm^3/2
* Infill: 10%
* Organic/tree supports on build Plate only - applicable only to camera gasket

Printer Settings
* Nozzle Temp: + 10 degrees from recommended (example: 238 degrees -> 248 degrees)
* Printer Speed Settings: 80%

# Assembly Instructions

## Required Materials

[image of all required materials spread out]

### Electronics
* [Raspberry Pi 5](https://a.co/d/7tA82tH)
* [Raspberry Pi AI Kit](https://a.co/d/cFKgjC3)
* [Raspberry Pi HQ Camera](https://www.raspberrypi.com/products/raspberry-pi-high-quality-camera/)
* [Geekworm X1200 5V UPS HAT Shield](https://a.co/d/7BpgLSZ)
* [CSI Flexible Ribbon Cable](https://a.co/d/jk2iAzb)
* [18650 Rechargeable Flat Top Batteries](https://a.co/d/gJS0iFu)

### 3D Prints
* Top enclosure
* Lower Enclosure
* Electronics Spacer Insert
* Hinge x2
* Snap Latch x2
* Button
* Camera Gasket
* Latch Gasket
* Port Plug

### Hardware
* [M2 heat thread inserts](https://a.co/d/2jUW1vb) x8
* [1/4”-20 heat thread insert](https://a.co/d/8aGgVlk) x1
* [M2.5 _mm long socket head screws]() x8
* [M2.5 nuts]() x8
* [M2 _mm long socket head screws]() x4
* [M2 _mm long socket head screws]() x4


### Tools
* Soldering Iron
* Hex Key Set
* Needle Nose pliers
* X-Acto Knife


## Assembly Steps

### Step 1 - Attach all heat thread inserts

[img]

* Insert the M2 heat thread inserts into the pcb holes in the lower enclosure and electronics spacer insert
* Insert the 1/4-20 heat thread insert into the mount hole on the bottom of the lower enclosure
* Low temperature for the soldering iron is all that is needed to soften the surrounding PLA
* Insert the heated tip of the soldering iron into the middle of the heat thread insert and press down slowly until the top of the insert is flush with the 3D print


### Step 2 - Insert the button into the button socket in the lower enclosure

[img]

* First test if the button easily sides into the socket
* If not, use an X-Acto knife to slightly shave away at the inner diameter of the socket until the button slides in easily


### Step 3 - Attach the 16mm stacking header supplied in the AI Kit to the Pi 5

[img]


### Step 4 - Insert MicroSD card into the Pi 5

[img]


### Step 5 - Insert the UPS and Raspberry Pi 5 in the lower enclosure

[img]

* Before inserting electronics, load up the UPS with both 18650 batteries and press the UPS on button to check continuity
* Place the UPS in the lower enclosure and then the Raspberry Pi 5, ensuring the mounting holes for each line up with the heat inserts


### Step 6 - Secure Pi 5 and UPS in place with the 4 _mm long M2 screws

[img]

* As you screw the electronics in place, monitor the alignment of the RP5 and UPS ports on the side of the enclosure
* If ports are misaligned with the holes, slightly adjust the positioning of the electronics accordingly
* Having a cable plugged through the enclosure into one or more of the ports during assembly can help with alignment


### Step 7 - Attach AI kit and HQ camera ribbon cable to th Pi 5

[img]

* Place the 


### Step 8 - Insert the electronics spacer insert into the lower enclosure

[img]


### Step 9 - Screw the AI Kit into the spacer insert

[img]


### Step 10 - Fit the latch gasket and camera gasket into the top enclosure

[img]


### Step 11 - Insert the HQ camera into the camera hole in the top enclosure & secure in place

[img]

* Remove the __ from the HQ camera if still attached
* Remove the two M2 screws at the bottom of the HQ camera to separate the PCB and the lens
* Firmly press the lens into the top enclosure camera hole until it is flush with the bottom side of the gasket
* Re-attach the PCB to the lens with the M2 screws
* Ensure that the ribbon cable port on the PCB is facing the square divot in the top enclosure (or else your video will be upside down!)


### Step 12 - Assemble the hinge

[img]

* 


### Step 13 - Assemble the snap latch

[img]

* 


### Step 14 - Attach the CSI ribbon cable to the HQ camera

[img]



### Step 15 - Attach the lens to the HQ camera base

[img]


### Step 16 - Snap the enclosure shut and use as intended!

[img]

* Snap latch design allows for easy access to the electronics enclosed within
* Port plug can be used to prevent water or other moisture from entering the enclosure through those holes
