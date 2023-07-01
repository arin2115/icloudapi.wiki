# Functions:

### `icloud.getDevices(callback)`
### `icloud.getLocationOfDevice(device, callback)`
### `icloud.getDistanceOfDevice(device, latitude, longitude, callback)`
### `icloud.alertDevice(deviceId, callback)`

# Callbacks:
### `icloud.getDevices(callback)`
* error (null if there is no error)
* devices (array with every device)

### `icloud.getLocationOfDevice(device, callback)`
* error (null if there is no error)
* address (address of device)

### `icloud.getDistanceOfDevice(device, latitude, longitude, callback)`
* error (null if there is no error)
* result.distance.text (Distance in kilometers)
* result.duration.text (Duration in hours, minutes)

### `icloud.alertDevice(deviceId, callback)`
* error (null if there is no error)