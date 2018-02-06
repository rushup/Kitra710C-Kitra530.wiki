All the sensors on the board can be interfaced through the Linux Industrial I/O interface (IIO).

You can explore the sensor by going into the devices bus folder:

`cd /sys/bus/iio/devices/`

`ls`

This command will list the different available sensors (iio:device1, iio:device2 ...).

To get the name of the sensor, go into one of the folders

`cd iio:device6`

and read the *name* virtual file

`cat name`

The devices folder used by the guide should correspond to the sensor, but it's better to check if it matches by reading the name virtual file.

If you are writing a software we suggest to always scan the device directory first:
```javascript
//NODEJS SCAN EXAMPLE
var fs = require('fs');
var path = require('path');
var iio_path = "/sys/bus/iio/devices/";
var devpath = "";

var iio_dirs = fs.readdirSync(iio_path);

//search for vl53l0x
for (var i = 0; i < iio_dirs.length; i++)
{
    var r = iio_dirs[i];
    var ret = fs.readFileSync(iio_path + r + "/name");

    if (ret.length > 0 && ret.indexOf("vl53l0x") >= 0)
    {
        devpath = iio_path + r;
        break;
    }
}
```

### Input device support

In case you prefer a driver working with the input interface, we provide the drivers for vl53l0x, lsm6dl, lsm303agr inside the kernel source code but they are not compiled.

Just do

`make ARCH=arm  kitra530_defconfig_input_sensors`

when building the kernel configuration instead of the default one.

## Accellerometer - LSM6DSL

LSM6DSL is an accellerometer and gyroscope sensor, you will see 2 diffrent devices for each functionality (accel and gyro).

```bash
cd iio:device2

cat name #lsm6dsl_accel is returned

cat sampling_frequency_avaiable #list supported sample rate

echo 26 > sampling_frequency #configure 26hz as sample rate

cat in_accel_x_raw #read x axes accelleromer value
```

For a real application you may require a raw flow of data with low overhead, in that case we will need to use the buffer:

```bash
# Enable channels we want to retrieve
echo 1 > scan_elements/in_accel_x_en 
echo 1 > scan_elements/in_accel_y_en 
echo 1 > scan_elements/in_accel_z_en 
echo 1 > scan_elements/in_timestamp_en #nanoseconds timestamp

# Enable buffer
echo 1 > buffer/enable
```

Now you can read the values from /dev/iio:device2

The format of the data is described in scan_elements/\<channel\>\_type.

To try it out:

```bash
dnf install kernel-tools

iio_generic_buffer --device-num 2 -g -c 10
```

![iio_d2](https://raw.githubusercontent.com/wiki/rushup/kitra530/reading-sesnors-res/iio_d2.PNG)


To handle high sample rate you will also require to modify /buffer/length and /buffer/watermark according to your requirements.

```bash
# Disable buffer
echo 0 > buffer/enable
```

### Event handling

The drivers embeds also event capabilities (tap, double tap, freefall, pedometer, tilt, wakeup).

On the device folder you can see diffrent events to enable.

Each event may require different sample rate to work correctly:

| Event      | Sample rate |
| ---------- | ----------- |
| Tap        | 416         |
| Double tap | 416         |
| Freefall   | 416         |
| Wakeup     | 416         |
| Tilt       | 26          |
| Pedometer  | 26          |


```bash
#Enable tilt
echo 1 > event_tilt_en
```

Now rotate the board at 180°

```bash
#Pop event buffer
cat event_pop_buffer_dbg #should print tilt,0,<timestamp>
```

To keep reading events you need to read this virtual file at a fixed rate (like 100ms).
If a new event is detect you will receive a string with this format:

\<event\>,\<extra data\>,\<timestamp\>

**event** can be tap, dtap, step, tilt, freefall, wakeup

**extra\_data** contains only the number of steps performed in case of a step event.

If no event was detected the file reading will throw a -EAGAIN (-11) error.

Actually the I/O standard has a different way to throw events then the one used by this driver, so you won't receive anything on IIO\_GET\_EVENT\_FD\_IOCTL.
For different reasons we had to do it in another way, but we are working on a solution to align it to the standard.

## Gyroscope - LSM6DSL

Works like the accellerometer but it should be on iio:device3

## Magnetometer - LSM303AGR

```bash
cd iio:device4

cat name #lsm303agr_magn is returned

cat sampling_frequency_avaiable #list supported sample rate

echo 10 > sampling_frequency #configure 10hz as sample rate

cat in_magn_x_raw #read x axes magnetometer value
```

For a real application you may require a raw flow of data with low overhead, in that case we will need to use buffer and triggers:

```bash
# Enable channels we want to retrieve
echo 1 > scan_elements/in_magn_x_en 
echo 1 > scan_elements/in_magn_y_en 
echo 1 > scan_elements/in_magn_z_en 
echo 1 > scan_elements/in_timestamp_en #nanoseconds timestamp

# Enable buffer
echo 1 > buffer/enable
```

Now you can read the values from /dev/iio:device2

The format of the data is described in scan_elements/\<channel\>\_type.

To try it out:

**On Fedora:**
```bash
dnf install kernel-tools
```
**On Ubuntu:**

Compile iio_generic_buffer.c here: https://github.com/torvalds/linux/tree/master/tools/iio

```bash
iio_generic_buffer --device-num 4 --trigger-name trigger1
```

To handle high sample rate you will also require to modify /buffer/length and /buffer/watermark according to your requirements.

## Accelerometer - LSM303AGR

Same as magnetometer but on iio:device0 and using trigger0 (lsm303agr_accel-trigger)

## Barometer - LPS22HB

```bash

cd iio:device5

cat sampling_frequency_avaiable #list avaiable sample rate

echo 10 > sampling_frequency #set 10hz

# Read pressure

cat in_pressure_raw

# Read board temperature

cat in_temp_raw

```

To convert raw data:

```javascript
//NODEJS EXAMPLE
fs = require('fs')

var lps22hb = '/sys/bus/iio/devices/iio:device5/'

fs.writeFileSync(lps22hb + 'sampling_frequency', "50");

var pressure = parseInt(fs.readFileSync(lps22hb + 'in_pressure_raw', 'utf8')) / (4096);

var temperature = parseInt(fs.readFileSync(lps22hb + 'in_temp_raw', 'utf8')) / 100;

console.log(pressure + "mBar")

console.log(temperature + "°C")

```

## Proximity - VL53L0X

```bash

cd iio:device6

cat in_proximity_range_avaiable #list avaiable range

echo speed > in_proximity_set_range #set speed mode

# Read proximity (mm)

cat in_proximity_input

```

Currently reading a oneshot proximity is the only operation allowed.

In the future we'll also provide a buffer stream on /dev/ to allocate proximity and signal rate measurements.


To perform more complex operation like custom calibration we suggest to use I2C1 on 0x29 address and using [ST official API](http://www.st.com/content/st_com/en/products/embedded-software/proximity-sensors-software/stsw-img005.html)

## DISCLAIMERS

Products and specifications discussed herein are for reference purposes only. All information discussed herein is provided on an "AS IS" basis, without warranties of any kind. This document and all information discussed herein remain the sole and exclusive property of Rush Up. No license of any patent, copyright, mask work, trademark or any other intellectual property right is granted by one party to the other party under this document, by implication, estoppel or other-wise.
Rush Up products are not intended for use in life support, critical care, medical, safety equipment, or similar applications where product failure could result in loss of life or personal or physical harm, or any military or defense application, or any governmental procurement to which special terms or provisions may apply. For updates or additional information about Rush Up products, contact Rush Up office. All brand names, trademarks and registered trademarks belong to their respective owners.