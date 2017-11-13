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

*note: full dimming only works on Kitra530. For Kitra710C dimming works only starting from 50%.*

## DISCLAIMERS

Products and specifications discussed herein are for reference purposes only. All information discussed herein is provided on an "AS IS" basis, without warranties of any kind. This document and all information discussed herein remain the sole and exclusive property of Rush Up. No license of any patent, copyright, mask work, trademark or any other intellectual property right is granted by one party to the other party under this document, by implication, estoppel or other-wise.
Rush Up products are not intended for use in life support, critical care, medical, safety equipment, or similar applications where product failure could result in loss of life or personal or physical harm, or any military or defense application, or any governmental procurement to which special terms or provisions may apply. For updates or additional information about Rush Up products, contact Rush Up office. All brand names, trademarks and registered trademarks belong to their respective owners.