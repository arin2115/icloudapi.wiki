# Examples

### Setup
```js
var icloud = require("apple-icloudapi");

icloud.icloudSettingsFile = "settings.json";
```

### Settings file
```json
{
    "apple_id": "mail@domain.tld",
    "password": "password",
    "googleApiKey": "google geocoding api key",
    "trustToken": "leave empty if you don't have one"
}
```

### Get list of devices
```js
icloud.getDevices(function(err, devices) {
  if (err) return console.error(err);

  devices.forEach(function(d) {
    console.log(d);
  });
});
```

### Get location of device
```js
icloud.getLocationOfDevice(device, function(err, location) {
  if (err) return console.error(err);

  console.log(location);
});
```

### Get distance to device
```js
icloud.getDistanceOfDevice(device, 51.9189046, 19.1343786, function(err, result) {
  if (err) return console.error(err);

  console.log(result.distance.text);
  console.log(result.duration.text);
});
```

### Alert device
```js
icloud.alertDevice(device.id, function(err) {
  if (err) return console.error(err);
});
```