Working in progress...

## Barometer

```javascript
fs = require('fs')

var lps22hb = '/sys/bus/iio/devices/iio:device5/'

fs.writeFileSync(lps22hb + 'sampling_frequency', "50");

var pressure = parseInt(fs.readFileSync(lps22hb + 'in_pressure_raw', 'utf8') * 100) / (4096 * 100);

var temperature = parseInt(fs.readFileSync(lps22hb + 'in_temp_raw', 'utf8')) / 100;

console.log(pressure)

console.log(temperature)

console.log("END");
```

