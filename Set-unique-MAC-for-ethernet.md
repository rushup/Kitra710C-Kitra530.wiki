Artik's ethernet has a random MAC generated during boot.

To get a unique MAC you can extract the MAC from wlan0 and set it to eth0.

### Create script for changing MAC address
```
vi /usr/bin/macchanger
```

Copy the following:

```
#!/bin/sh

# Get wlan0 mac
HWaddr=`ifconfig -a | grep wlan0 | grep HWaddr | sed 's/.*HWaddr //'`

# set wlan0 mac to eth0
ifconfig eth0 hw ether $HWaddr

HWaddr=`ifconfig -a | grep eth0 | grep HWaddr | sed 's/.*HWaddr //'`
echo "ETH0_HWaddr: $HWaddr"

exit 0

```

### Set permissions
`chmod +x /usr/bin/macchanger`

### Create systemd service

`vi /etc/systemd/system/macspoof.service`

Copy the following:
```
[Unit]
Description=macchanger on eth0
Wants=network-pre.target
Before=network-pre.target
BindsTo=sys-subsystem-net-devices-eth0.device
After=sys-subsystem-net-devices-eth0.device

[Service]
ExecStart=/usr/bin/macchanger
Type=oneshot

[Install]
WantedBy=multi-user.target
```

### Enable service
`systemctl enable macspoof.service`

### More

You can also get the serial number with the following command:

Kitra710C:

`cat /sys/firmware/devicetree/base/serial-number`

Kitra530:

`cat /proc/cpuinfo`