
![external-io](https://raw.githubusercontent.com/wiki/rushup/kitra530/external-io/external-io.png)

### PWM - DO

`cd /sys/class/pwm/pwmchip0`

`echo 0 > export`

`echo 2 > export`

`cd pwm0`

`echo 1000000 > period  #Setting 1Khz`

`echo 500000 > duty_cycle # 50% Duty cycle`

`echo 0 > duty_cycle # 100% Duty cycle`

`echo 1000000 > duty_cycle # 0% Duty cycle`

`echo 1 > enable`

| Linux | Label |
| ----- | ----- |
| pwm0  | PWM1  |
| pwm2  | PWM0  |


If you have some issue and not see any output, try toggling the enable file.

`echo 0 > enable`

`echo 1 > enable`

### ADC

`cd /sys/devices/platform/c0000000.soc/c0053000.adc/iio\:device1`

`cat in_voltage0_raw #Read adc value`

### UART

Serial is on /dev/ttyAMA4 or ttySAC4

You can run a serial terminal on ttyAMA4:

`screen /dev/ttyAMA4 115200`

You may need to install screen:

`apt-get install screen`

### I2C

The bus avaiable from the external connector is the 2nd.

You can use the bus with any avaiable linux tool or with custom i2c libraries.

Check [i2cget](http://manpages.ubuntu.com/manpages/wily/man8/i2cget.8.html), [i2cset](http://manpages.ubuntu.com/manpages/wily/man8/i2cset.8.html).

You can scan all avaiable devices on bus 2 with:

`i2cdetect 2`