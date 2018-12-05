Configuration is stored in json file `MobileManager/ConfigFiles/managerconfig.json`. You can change any of these to suite your needs.

Default configuration:
```
{
  "ListeningPort": 9876,
  "IosDeviceServiceRefreshTime": 10000,
  "ReservationServiceRefreshTime": 10000,
  "AndroidDeviceServiceRefreshTime": 10000,
  "GlobalReconnectTimeout": 5000,
  "AppiumPortRangeMin": 1234,
  "AppiumPortRangeMax": 1333,
  "AppiumLogFilePath": "~/appium/",
  "IdeviceSyslogFolderPath": "~/ideviceSyslog/",
  "XcodePath": "/Applications/Xcode.app",
  "IosDeveloperCertificateTeamId": "",
  "ListeningIpAddress": "",
  "AndroidServiceEnabled": true,
  "IosServiceEnabled": true
}
```

### ListeningPort
Port where the MM will be listening for API requests.

### IosDeviceServiceRefreshTime
How often we want to check for iOS devices status - offline->online / online->offline.
The value is in milliseconds.

### AndroidDeviceServiceRefreshTime
How often we want to check for Android devices status - offline->online / online->offline.
The value is in milliseconds.

### ReservationServiceRefreshTime
How often we want to try the apply reservation process - taking queued reservations and trying to apply them.
The value is in milliseconds.

### GlobalReconnectTimeout
How long to wait for any API request.
The value is in milliseconds.

### AppiumPortRangeMin - AppiumPortRangeMax
Appium needs to have a specific range of ports. Every reserved device will take up to 3 ports (Android 2, ios 3). If we don't have any available port, the reservation will not be successful.

### AppiumLogFilePath
Where to store appium logs on local disk.

### IdeviceSyslogFolderPath
Where to store idevice Syslog from iOS devices on local disk.

### XcodePath
The path to Xcode application on MAC OS.

### IosDeveloperCertificateTeamId
Developer certificate, that is required for iOS authentication. Check XCODE installation guide for ways how to get it.

### ListeningIpAddress
Specify IP address that will be used if RunLocalEndpoint is set to false. If not set, it will use the first IP address from the network manager.
MM always listens also on localhost.

### AndroidServiceEnabled
Set true to enable Android phones connectivity to the manager.

### IosServiceEnabled
Set true to enable iOS phones connectivity to the manager. [ONLY WORKS ON MAC OS SYSTEM!]
