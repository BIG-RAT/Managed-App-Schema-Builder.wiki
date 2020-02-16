Allows admins to choose a setting from a list of items that each correspond to a string.

[![Managed App Schema Builder app string from list](images/app_window_string_from_list_description.png)](images/app_window_string_from_list_description.png)

When choosing this value type, the window changes to let you enter a comma-separated list of choices and a comma-separated list of corresponding integers.

[![Managed App Schema Builder app string from list](images/app_window_string_from_list_choices.png)](images/app_window_string_from_list_choices.png)

A manifest choice for a fictional app called Disk Manager includes the following:

```
"primaryServer": {
	"title": "Primary server",
	"description": "Choose Disk Manager’s primary working server.",
	"property_order": 25,
	"anyOf": [
		{"type": "null", "title": "Not Configured"},
		{
			"title": "Configured",
			"type": "string",
			"options": {
				"enum_titles": ["Server 1", "Server 2", "Server 3"]
			},
			"enum": ["server1.mooserat.com", "server2.mooserat.com", "server3.mooserat.com"]
		}
	]
},
```

Jamf Pro will display:

[![Jamf Pro choices display](images/jamf_pro_list_from_choices_string.png)](images/jamf_pro_list_from_choices_string.png)

This generates the XML equivalent of:

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>primaryServer</key>
    <string>server2.mooserat.com</string>
  </dict>
</plist>
```

For additional schema formats, continue to...

[boolean](./boolean)