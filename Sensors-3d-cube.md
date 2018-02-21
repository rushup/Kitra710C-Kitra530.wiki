# Cube
## 1.0 Introduction

This demo show the use of the sensors (accelerometer, gyrscope) mounted on the board. In particular the use of the Euler Angles (Yaw, Pitch and Roll) rotates the cube shown on the dislpay.

## 1.1 Install Qt on the board
* Open PuTTY and connect the board with IP address
* Follow the guide "Using Qt" [Artik documentation - Display](https://developer.artik.io/documentation/developer-guide/multimedia/display.html)

## 1.2 Clone the repository

`# apt-get install git build-essential`

`# git clone https://github.com/rushup/Kitra710C-3d-cube-sensors.git`

## 1.3 Build and run the project

* Build the project

`# qmake`

`# make`

* Run the project

`# ./cube`

* Move the board and see the rotation of the cube
* Tap the cube with a Mouse to calib the value of the angles

![](https://raw.githubusercontent.com/wiki/rushup/kitra530/sensors-3d-cube/cube_image.PNG)
