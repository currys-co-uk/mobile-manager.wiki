Currently, we have the following states:
* Unknown
* Online
* Offline
* Locked
* LockedOffline
* Initialize
* FailedToInitialize

Reservation can be created for any device state, but only "Online" devices will lead to successful reservation. All others will be queued and will wait until selected device is online.

## Unknown
This state should not be present, but if this happens, something really bad happened and needs to be investigated by operator.

## Online
The device is ready and available for reservations.

## Offline
The device is not connected to MM or there is some kind of connection issue.

## Locked
The device is locked by a reservation and is not available for other users.

## LockedOffline
The device is locked by a reservation and is not connected to MM (or there is some kind of connection issue).

## Initialize
The device is in the initialization phase - this state is shown when a device is connected to MM for the first time.

## FailedToInitialize
The device initialization process failed to complete - this device is not available for processing and needs to be reviewed by operator.