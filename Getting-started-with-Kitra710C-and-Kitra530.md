
## 1.0 BOARD REFERENCE

![img1](https://raw.githubusercontent.com/wiki/rushup/kitra530/getting-started-res/img1.png)

![img2](https://raw.githubusercontent.com/wiki/rushup/kitra530/getting-started-res/img2.png)

Check the [datasheet](https://github.com/rushup/Kitra530/tree/master/Datasheets) for details

## 2.0 FIRST STEPS

### 2.1 Hardware required

-   Kitra710C or Kitra530 board
-   12V power supply
-   1 micro-usb cable
-   1 PC
-   Wi-Fi access point with internet connection

### 2.2 Software required

**Windows**:

-   Latest Kitra710C or Kitra530 image (http://rushup.tech/kitra530/ or http://rushup.tech/kitra710C/)
-   [Etcher](https://etcher.io/) or equivalent software to flash the image into a micro-SD card
-   Tera Term Serial port terminal (https://osdn.net/projects/ttssh2/releases/) or equivalent

**Linux** (Ubuntu):

- Latest Kitra710C or Kitra530 image (http://rushup.tech/kitra530/ or http://rushup.tech/kitra710C/)
- [Etcher](https://etcher.io/) or equivalent software to flash the image into a micro-SD card
- Screen (apt-get install screen)

### 2.3 First setup

- Unplug the board from any power supply


- Flash a micro-SD card with the downloaded image
  ![img3](https://raw.githubusercontent.com/wiki/rushup/kitra530/getting-started-res/img3.1.png)
- Insert the micro-SD card into the board
- Set the BOOT switch pin 4 ON and leave the other to OFF

   ![](https://raw.githubusercontent.com/wiki/rushup/kitra530/getting-started-res/img3.2.png)

-  Plug the antennas

   -  **Caution**: Do not apply power (enable) the radio chips before connecting antennas or damage to the chip may result. 

   -  **5GHz Wi-Fi prescription**: In the frequency band 5150-5350 MHz, the use of the Kitra530 and Kitra710C
     with Wi-Fi wireless communications are restricted to indoor use only.

-  Plug the micro-usb cable from USB-DBG to a PC


- Open the serial terminal on the PC and select the COM port of the device.

  **Windows**:

  Control Panel->Device Manager

  ![](https://raw.githubusercontent.com/wiki/rushup/kitra530/getting-started-res/img3.2.1.jpg)
  
  Select Serial COMX in Tera Term with baudrate set to 115200.

  **Linux**:

  `dmesg | grep tty`

  `screen /dev/ttyUSBX 115200`

- Plug the power supply (12V)

- The board will turn on automatically

When you seen the following:

![](https://raw.githubusercontent.com/wiki/rushup/kitra530/getting-started-res/img3.3.1.jpg)

That means the flashing has finished.

- Unplug the power supply

- Set the all BOOT switch pins to OFF

   ![](https://raw.githubusercontent.com/wiki/rushup/kitra530/getting-started-res/img3.4.png)

- Turn on the board

   ![](https://raw.githubusercontent.com/wiki/rushup/kitra530/getting-started-res/img3.5.png)

User and password are **root** by default.

## 3.0 COMMUNICATE WITH ARTIK

### 3.1 Connect to WiFi

Connect to your Wi-Fi network:

**Using connection manager**:

Run:
`connmanctl`

You will get a new '>' prompt.

```
>scan wifi
>agent on
>services
>connect wifi_xxxx
>quit
```

Once the Wi-Fi is configured, you can connect with ssh from your PC. You can check your ip address with:

`ifconfig wlan0`

If you need to set a static ip:

```
connmanctl config wifi_xxxx --ipv4 manual <ip> <subnet> <gateway>
connmanctl config wifi_xxxx --nameservers 8.8.8.8
```

At next reboot the board will connect to the network by itself.

**Manual configuration**:

Do not do this if you already connected with a connection manager.

```
systemctl stop connman
systemctl disable connman
systemctl enable wpa_supplicant
wpa_passphrase <SSID> <PASSWD> >> /etc/wpa_supplicant/wpa_supplicant.conf
systemctl restart wpa_supplicant
# wait some seconds
iwconfig # check if <SSID> was joined
dhclient wlan0 #Get valid ip address
```
At next reboot you will only need to run `dhclient wlan0`.

### 3.2 Bring Artik up-to-date
```
$ apt-key add /var/lib/apt/keyrings/artik-platform-keyring.gpg

$ echo "deb http://repo.artik.cloud/artik/bin/pub/artik/ubuntu xenial main" > /etc/apt/sources.list.d/artik-e2e-sources.list

$ apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 55955AEB

$ apt update
```

### 3.3 Node red installation (Fedora)

You need to install node, npm, node-red and node-red-contrib-kitra.
```
$ dnf update

$ dnf install node

$ dnf install npm

$ npm cache clean -f #to download last nodejs version

$ npm install -g n #to download last nodejs version

$ n stable #to download last nodejs version

$ reboot #required for upgrade

$ npm install -g node-red
```

### 3.4 Node red installation (Ubuntu)

```
$ sudo apt-get update

$ curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -

$ sudo apt-get install -y nodejs

$ sudo apt-get install -y build-essential

$ sudo npm install -g --unsafe-perm node-red
```

### 3.5 Node red execution

Check your ip address with *ifconfig wlan0* and write it down.

Now start node-red:
```
$ node-red
```
*If you want to stop it, press ctrl-c*

![](https://raw.githubusercontent.com/wiki/rushup/kitra530/getting-started-res/img4.png)

Open a browser and write in the url bar the address you writed down
before, adding :1880 in the end.

```
Ex. 192.168.0.130:1880
```

You should see something like this:

![](https://raw.githubusercontent.com/wiki/rushup/kitra530/getting-started-res/img4.1.png)
```
Now select on the top-right menu "manage palette" and install these packages:

- node-red-contrib-kitra530
```

Kitra530 and kitra710C have the same sensor, future Kitra710C package will just be a mirror of Kitra530.

## 4.0 WRITING YOUR OWN NODE-RED APPLICATION

After the installation of the node-red-contrib-kitra530 package, you will
see at the left side panel a list of kitra530 nodes. Those help you interaction with sensors and io of the board.

## 5.0 LED EXAMPLE

### 5.1 Setup the example

Drag into the flow an inject node (from input category) and a 'Set Leds Color' node from Kitra530 nodes.

![](https://raw.githubusercontent.com/wiki/rushup/kitra530/getting-started-res/img5.1.png)

Connect them

![](https://raw.githubusercontent.com/wiki/rushup/kitra530/getting-started-res/img5.2.png)

Double click on 'Set Leds Color' node

![](https://raw.githubusercontent.com/wiki/rushup/kitra530/getting-started-res/img5.3.png)

Insert any 24bit hex color in the Color field and a value from 0 to 100 for the intensity field.

### 5.2 Trying it out

Press the Deploy button on the top-right of the screen.

![](https://raw.githubusercontent.com/wiki/rushup/kitra530/getting-started-res/img5.4.png)

Now click the button of the first inject node:

![](https://raw.githubusercontent.com/wiki/rushup/kitra530/getting-started-res/img5.5.png)

You will see the led coloring RED.

*Note: Dimming values only works on Kitra530, for Kitra710C only ON/OFF is supported.*

## 6.0 PREPARING ARTIK.CLOUD

Before proceeding with the next example, we need to configure our artik cloud account.

Follow the artik cloud tutorial: [*click here*](https://developer.artik.io/documentation/advanced-concepts/mqtt/color-mqtt-client.html)

To create a manifest compatible with the next demo, create a new field called “prox1”.

## 7.0 SENSOR EXAMPLE

Create the following flow:

![](https://raw.githubusercontent.com/wiki/rushup/kitra530/getting-started-res/img7.1.png)

The green node is a debug node. Double click on it and configure output as "complete msg object".

Every time you click on the timestamp you will see the new measurement in the debug log, inside the field **msg.proximity**.



**Connecting to artik.cloud:**

1)  Remove the debug node

2)  Drag a function node and attach it to 'Get Proximity' node

3)  Double click on the function node, put the following code:

```json
msg.headers = {

"Content-Type": "application/json",

"Authorization": "Bearer [YOUR_AUTHORIZATION_TOKEN]"

};

msg.payload = {
"data": {"prox1": msg.proximity},

"sdid": "[YOUR_DEVICE_ID]",

"type": "message"
};

return msg;
```

4)  Press ok

5)  Drag an http request node and attach it to the function node

![](https://raw.githubusercontent.com/wiki/rushup/kitra530/getting-started-res/img7.2.png)

6)  Double click on the http request module, and fill the url field with:


*https://api.artik.cloud/v1.1/messages*

7)  Now every proximity value received will be sent to artik.cloud

You can now issue automatic reading by double clicking on the inject
node and setting the “Repeat” field to “interval”.

## 9.0 CUSTOM KERNEL

You may also be interested in changing kernel configuration.
You can find the kernel source code here:

* [Kitra710C](https://github.com/rushup/Kitra710C-kernel)
* [Kitra530](https://github.com/rushup/Kitra530-kernel)

## 10.0 OTHER RESOURCES

Check the other wiki pages for additional information and tutorials: [LINK](https://github.com/rushup/Kitra530/wiki)

Detailed information for sensor and hardware can be found inside the datasheet: [LINK](https://github.com/rushup/Kitra530/tree/master/Datasheets)

## 11.0 DISCLAIMERS

Products and specifications discussed herein are for reference purposes only. All information discussed herein is provided on an "AS IS" basis, without warranties of any kind. This document and all information discussed herein remain the sole and exclusive property of Rush Up. No license of any patent, copyright, mask work, trademark or any other intellectual property right is granted by one party to the other party under this document, by implication, estoppel or other-wise.
Rush Up products are not intended for use in life support, critical care, medical, safety equipment, or similar applications where product failure could result in loss of life or personal or physical harm, or any military or defense application, or any governmental procurement to which special terms or provisions may apply. For updates or additional information about Rush Up products, contact Rush Up office. All brand names, trademarks and registered trademarks belong to their respective owners.