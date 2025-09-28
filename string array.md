Allows admins to build a list of strings for use in the application.

![Managed App Schema Builder app string array](./images/app_window_string_array.png)


A manifest for an app would include the following:

```
"scoreText": {
	"title": "Score as text",
	"description": "term for the score",
	"property_order": 40,
	"type": "array",
	"items": {
		"type": "string",
		"title": "score term"
	},
	"options": {
		"infoText": ""
	},
	"links": [
		{
			"rel": "Tennis Scoring",
			"href": "https://www.usta.com/en/home/improve/tips-and-instruction/national/tennis-scoring-rules.html"
		}
	]
}
```

Initially Jamf Pro will display:

![Jamf Pro initial array](./images/jamf_pro_string_array_initial.png)

With values added:

![Jamf Pro final array](./images/jamf_pro_string_array_values.png)


This generates the XML equivalent of:

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>score term</key>
	<array>
		<string>love</string>
		<string>fifteen</string>
		<string>thirty</string>
		<string>forty</string>
		<string>deuce</string>
	</array>
  </dict>
</plist>
```
