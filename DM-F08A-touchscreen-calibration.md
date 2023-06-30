This guide will go trough how to calibrate LCD Monitor DM-F08A. This will be done using Xinput_calibrator. This is a generic touchscreen calibration program for X.org. It needs no special drivers and is ideal for X based graphical interfaces. 

Before you start, you need a small pointy tool to accurately calibrate the screen.

* For xinput_calibrator to be able to identify the touchscreen and correctly calibrate it, run
  ```bash
  sudo apt install xserver-xorg-input-evdev
  sudo apt remove xserver-xorg-input-libinput
  ```
* Reboot your computer

* Install `Xinput_calibrator`

    `sudo apt install xinput-calibrator`


* Run the command `xinput_calibrator` in the command prompt.

* Graphics with a cross hair will be shown

  ![image](https://github.com/oyvinddenvik/rpm-controller/assets/35425423/fc0d5653-3745-4bd9-9be0-479cd07f9065)

* Touch the cross hair with a small pointy tool until it turns from red to white.

* Once the calibration has completed for all 4 cross hairs, it will automatically exit and the calibration information will be shown in the terminal. As mentioned, copy the section in the file specified. An example is shown below

  ![image](https://github.com/oyvinddenvik/rpm-controller/assets/35425423/f062da47-b34a-441f-9b69-53a542626f34)

 









