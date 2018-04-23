## Device Side

### Configure bluetooth service with compatible mode

Edit /etc/systemd/system/bluetooth.target.wants/bluetooth.service

`vi /etc/systemd/system/bluetooth.target.wants/bluetooth.service`

Change

`ExecStart=/usr/lib/bluetooth/bluetoothd`

To

`ExecStart=/usr/lib/bluetooth/bluetoothd -C`

And save.

### Change discoverable timeout

Edit /etc/bluetooth/main.conf and set DiscoverableTimeout to 0

### Create a new script that will create the server and enable discovery:

**WARNING**: With this configuration bluetooth pairing is acceppted by default and so the device is vulnerable to undesired connection. To disable it set 'pairable' to off.

`vi /usr/bin/bluetooth-ssh`

```
#!/bin/sh

sudo bluetoothctl <<EOF
power on
discoverable on
pairable on
agent NoInputNoOutput
default-agent 
EOF

sdptool add --channel=3 SP
rfcomm watch /dev/rfcomm0 3 /sbin/agetty rfcomm0 115200 linux
```

Set permissions:

`chmod +x /usr/bin/bluetooth-ssh`


###  Create a new service:

`vi /etc/systemd/system/bluetooth-ssh.service`

and paste the following
```
[Unit]
Description=Bluetooth SSH
Wants=bluetooth.target
After=bluetooth.target

[Service]
ExecStart=/usr/bin/bluetooth-ssh
Type=oneshot

[Install]
WantedBy=multi-user.target
```

### Enable and start the service

`systemctl enable bluetooth-ssh`

`systemctl restart bluetooth-ssh`

### Enable root login (optional)

`echo "rfcomm0" >> /etc/securetty`

## PC Side

### Windows

Add a new Bluetooth device on Windows settings, go to "Advanced options"->"COM Port" and check on which COM port the device was mapped. You need to write down the out port.

Open any terminal like Putty or TeraTerm and use the Serial COM read before.

### Linux

`sudo rfcomm connect 0 <DEVICE_MAC> 3`

`screen /dev/rfcomm0 115200`






