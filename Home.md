# Plans for Pullover 0.4.x

* Modularize and clean up code (React, react-router, redux, ES6/7)
* Notification history for Windows (Mac has this already with the notification center)
* Notification sounds (Mac also has this thanks to notification center)
* Only show last X messages (so machines that are only used once every two weeks will not be flooded with notifications)
* Priority filtering (don't show if priority is X or less)
* Priority highlighting (different appearance for high priority messages)
* Write and ship small FAQ 
* Also add some explanation to settings
* Acknowledge notifications


## Needed flux stores

### Pushover store

* **userKey**
* **userSecret**
* **deviceName**
* **deviceId**

Needs to be persisted in localStorage

### Settings

* **runOnStartup**
* **displayTime**
* **useWinNotifications**
* **ignoreCurrentUpdate**
* **showLastXMessages**
* **filterPriority**

### Notifications

Array of notifications. Also needs to be persisted, maybe [PouchDB](https://github.com/nolanlawson/pouchdb-nw)
```Json
{
  "id":1,
  "message":"This message confirms that you are now able to receive messages on this device (my_device).\n\nVisit https://pushover.net/apps to view apps, plugins, and services to use with Pushover.",
  "app":"Pushover",
  "aid":1,
  "icon":"HopmnR5uQ4cmXen",
  "date":1409605784,
  "priority":0,
  "acked":0,
  "umid":1,
  "title":"Welcome to Pushover!"
}
```

### Connection and synchronization status

* **connectionState**
* **lastSync**
* **errorMessage**




