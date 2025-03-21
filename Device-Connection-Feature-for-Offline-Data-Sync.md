***THIS FEATURE IS EXPERIMENTAL***

This PR introduces a feature for connecting devices to enable offline data sharing.

## Overview
This feature allows devices to share data during a vaccination session. The types of data shared between devices include:
- Stock information
- Vaccination session details
- Client information that changes during the session
- Immunization queue details

## How It Works
### Step 1: Granting Permissions
Before using this feature, you must grant specific permissions. These permissions vary across different Android versions but generally include:
- Location permission
- Nearby services permission (Android 14 and above)
- WiFi access permissions

**Note:** If any of these permissions are denied, the feature will not function.

### Step 2: Selecting a Main Device
To establish a connection between two or more devices, one must be designated as the main device. This device is responsible for starting and ending the session. Other devices will only be able to edit the session.

**Compatibility Note:** The main device should have a lower Android version than the connecting devices to ensure compatibility.

### Step 3: Creating a Network Group
On the main device:
1. Navigate to **Settings > Device Connection > Create Network Group**.
2. This will set up a new network group, allowing other devices to connect.
3. Once created, you will see the connection details.

**Troubleshooting:** If an error occurs at this stage, ensure that:
- The necessary permissions have been granted.
- The device is not busy.
- Restarting the app may resolve the issue.

### Step 4: Connecting a Device to the Main Device
On the other device:
1. Navigate to **Settings > Device Connection > Join an Existing Network**.
2. A list of available devices will appear within a few seconds.
3. Locate and select the device matching the main device’s group ID.
4. This will initialize a connection between the two devices.

If the connection is successful, a page displaying connection details will appear. If data sharing is not enabled automatically, tap the **Connect for Data Sharing** button to activate it.

**Initial Data Flow:** Upon connection, data initially flows **one way** from the main device to the connecting device.

**Android 14+ Users:** On some devices, a prompt will appear on the main device asking for connection permission. Tap **Accept** within a few seconds; otherwise, the connection will fail.

### Step 5: Confirming the Connection
Once the devices are successfully connected:
- The network status icon in the app’s top bar will change to a device connection icon, indicating an active connection.
- To manage the connection, tap the icon to navigate to the connection settings page.

## Important Notes
- This is an **experimental feature** with limited testing. Expect potential bugs.
- Initial data synchronization is **one-way** from the main device to the connecting device.
- This feature **may impact app performance**. Further testing will help identify optimization areas.
- Data lists affected by sync are configured to refresh automatically, but this is not always guaranteed. You may need to refresh manually.
- **Only the main device** can create or end a session. Connecting devices can only edit the session.
- Ensure that connecting devices do not have active sessions before joining the main device.
- This implementation increases the app bundle size. We are looking into how to optimize this

This feature is a work in progress, and feedback is welcome to improve its functionality!

