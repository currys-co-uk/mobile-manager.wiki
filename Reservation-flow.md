
# Description
In order to work with a mobile device, it is required to create a reservation for that device. You can select a device by a vast range of parameters like:
* Device Id
* Name
* Type (iOS/Android)
* Version
* ...

We also support wildcards, so you can select device by partial matches.
* Version: 11.4.*
* Name: TeamAlfa_iPhone_*

Device reservation can be done in multiple ways:

## Reservation API
### Create new reservation
To create a reservation, you have to send a POST request to MobileManager reservation API endpoint. This is a request to reserve a device by its ID.


```
http://localhost:5000
POST /api/v1/reservation
content-type: application/json

{
  "requestedDevices": [
    {
    	"deviceId": "1234567890"
    }
  ]
}
```

You will receive the following information about your reservation:
* ID of created reservation
* List of Requested devices

```
{
    "id": "d9224192dee54d768bed254f",
    "dateCreated": "2018-09-01T14:00:30.542717+02:00",
    "requestedDevices": [
        {
            "deviceId": "1234567890"
        }
    ]
}
```
### Is the reservation applied?
The next step is to take the reservation ID from the previous step and issue a GET request to find out if our reservation was already applied.

```
http://localhost:5000
GET /api/v1/reservation/applied/d9224192dee54d768bed254f
```

There are two possible responses:

**1. Reservation is NOT yet applied**
```
Reservation not found in the database.
```
**2. Reservation is applied successfully**
```
{
    "id": "d9224192dee54d768bed254f",
    "dateCreated": "2018-09-01T14:12:35.986011",
    "reservedDevices": [
        {
            "deviceId": "1234567890",
            "appiumEndpoint": "http://localhost:1234/wd/hub"
        }
    ]
}
```

## Reserve multiple devices at once
You are able to reserve multiple devices with one Reservation. The reservation will lock down all devices as soon as all of them are available. Until all the devices are locked, they can be used by other reservations.

_This is likely to change in a future update, allowing the possibility to "soft lock" devices so other reservation won't use them._


To reserve multiple devices, simply add any additional required devices to the reservation's requested devices list.

### By DeviceType
```
http://localhost:5000
POST /api/v1/reservation
content-type: application/json

{
  "requestedDevices": [
    {
    	"deviceType": "iOS"
    },
    {
    	"deviceType": "Android"
    }
  ]
}
```

### By Properties
```
http://localhost:5000
POST /api/v1/reservation
content-type: application/json

{
  "requestedDevices": [
    {
      "Properties": [
        {
          "key": "ProductVersion",
          "value": "11.4.*"
        }
        ]
    },
        {
      "Properties": [
        {
          "key": "ProductVersion",
          "value": "11.3.1"
        }
      ]
    }
  ]
}
```
