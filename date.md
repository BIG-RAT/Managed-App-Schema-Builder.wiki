A date allows admins to specify a setting in date format (e.g. `2019-07-20T20:01:20Z`).

[![Managed App Schema Builder app date](images/app_window_date.png)](images/app_window_date.png)

A manifest date for a fictional app called Disk Manager includes the following:

```
"maintenanceDate": {
	"title": "Maintenance date",
	"description": "Set Disk Manager reminder to renew maintenance.",
	"property_order": 6,
	"anyOf": [
		{"type": "null", "title": "Not Configured"},
		{
			"title": "Configured",
			"type": "date"
		}
	]
},
```

Jamf Pro will display:

[![Jamf Pro date display](images/jamf_pro_date.png)](images/jamf_pro_date.png)

This generates the XML equivalent of:

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>maintenanceDate</key>
    <date>2019-07-20T20:01:20Z</date>
  </dict>
</plist>
```

For additional schema formats, continue to...

[integer](./integer)