Electronic speed controllers (ESCs) are used in robotics applications to control the speed of motors.
The most basic ESCs use a PWM signal to drive MOSFET gates that control current to motor coils in a specific sequence.
The faster the sequence goes, the faster the motor spins.
More advanced ESCs will have CANbus or other interfaces that allows applications to have more precise control over ESC settings and features.
Some examples of common ESCs are given below

| **BlueRobotics Basic ESC** | **REV Robotics SparkMAX ESC** | **Flipsky VESC** |
|----------------------------|-------------------------------|------------------|
| ![BESC30-R3-3](https://github.com/Legohead259/MicroROS-ESC-Firmware/assets/8077426/497286ad-6d68-4d12-b2c8-a25da0736db4) | ![image](https://github.com/Legohead259/MicroROS-ESC-Firmware/assets/8077426/bbed1a92-9700-4dca-84fd-fa77f7df6a56) | ![image](https://github.com/Legohead259/MicroROS-ESC-Firmware/assets/8077426/5c59b2b4-3f3d-4781-a2c7-6a564969e3de) |
| From [BlueRobotics](https://bluerobotics.com/store/thrusters/speed-controllers/besc30-r3/) | From [REV Robotics](https://www.revrobotics.com/rev-11-2158/) | From [Flipsky](https://flipsky.net/collections/v6-series/products/flipsky-mini-v6-mk5-with-power-button-base-on-vesc6-6-with-aluminum-anodized-heat-sink) |

Basic ESCs that use PWM signals are good for simplistic applications where the motor just needs to rotate at a speed and does not need any special algorithms running on the ESC itself.
More advanced ESCs like the SparkMAX and VESC are useful for complex applications because their