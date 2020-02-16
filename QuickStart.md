_Click images to view full size_

[![Managed App Schema Builder app window and elements](images/app_window_elements.png)](images/app_window_elements.jpg)

1. After launching the app, enter an app name and/or app domain name in the Preference Domain field.

2. Provide a useful description of this manifest in the Domain Description field. This will be visible to the admin in Jamf Pro.

3. Click the Add button ( + ) to add a new key to the manifest.  
  
  [![Managed App Schema Builder app window for new key](images/app_window_new_key.png)](images/app_window_new_key.jpg)

4. Adjust the Key Friendly Name field to provide a short but descriptive name for the new key. This will be visible to the admin in Jamf Pro.

5. Add a complete description of this key and what it manages when configured. Be brief but detailed. This will be visible to the admin in Jamf Pro.

6. Choose the value type for this key in the dropdown menu. If choosing *integer (from list)*, add human-readable values and corresponding integer values.  
  
  [![Managed App Schema Builder app window for new key](images/app_window_integer_from_list.png)](images/app_window_integer_from_list.jpg)

7. Continue adding keys and values (steps 3 - 6) until all keys are added.

8. Click the Save button to export the JSON Schema manifest to a file.

9. To edit a manifest file, click the Import button and choose the JSON Schema manifest file. (Note: This only supports manifest files created by this app.)

For details about the format of the JSON file, continue to...

[Schema](./Schema)