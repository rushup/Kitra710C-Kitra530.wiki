The board provide a RGB led that you can easily control from the userspace.

```bash
cd /sys/class/leds

ls #you should see blue, green, red folders

# All on 100% duty cycle

echo 255 > blue/brightness
echo 255 > red/brightness
echo 255 > green/brightness

# All on 50% duty cycle

echo 127 > blue/brightness
echo 127 > red/brightness
echo 127 > green/brightness

# All off

echo 0 > blue/brightness
echo 0 > red/brightness
echo 0 > green/brightness
```