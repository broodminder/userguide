# BroodMinder-BEES App

## Overview

This section covers the core features of the BroodMinder BEES app and how to use them effectively. There is also a brief introductory [video](https://youtu.be/88kPkSxHzRE) available to help you get started.

The BEES app is designed by beekeepers for beekeepers, bringing together hive monitoring, inspections, device management, and record keeping into a single workflow.

Key features include:

- One-touch reading of all BroodMinder sensors within Bluetooth range
- Apiary overview with weather forecasts and nectar flow information
- Hive overview showing brood level, productivity, weight, and internal conditions
- Powerful voice-enabled apiary and hive logbook with predefined tags
- Inspection workflows with integrated **Queen Minder** support
- Manage apiaries, hives, plants, and device locations
- **Plants module** for recording and managing forage plants around your apiaries
- Battery Saver mode for supported devices to maximize battery life
- Automatic synchronization with MyBroodMinder.com
- Support for BroodMinder SubHub devices
    - Real-time device signal monitoring
    - Read composite logs and automatically assign data to the correct devices

## Basic Operation

### First Time

- Download BroodMinder BEES from your app store.
- Start the app and sign in with your MyBroodMinder.com account (or create one).
- Create an Apiary and Hive from the **Manage** tab.
- The **Devices** tab automatically displays:
    - all BroodMinder devices you own
    - nearby BroodMinder devices detected via Bluetooth
- Claim your devices and assign them to their locations within each hive.

### Daily Use

- Open the **Manage** tab and press **Sync** to read stored data and synchronize with MyBroodMinder.com.

!!! tip
    If your apiary uses a Cellular, WiFi, LoRa, or SubHub gateway, manual synchronization is generally unnecessary.

- Review hive and apiary status from the **Hives** and **Apiaries** tabs.
- Record inspection notes during hive visits.
- If you collected data while offline, simply open the app once internet connectivity is restored and synchronization will occur automatically.


## APIARIES Tab

The Apiaries tab displays information about the selected apiary.

![Apiaries TAB](../assets/40_beesApp.assets/Apiary.png#largeImg)

1. Notes from the latest inspection appear in the upper-left corner, while expected nectar flow (based on WeatherSource forecasts) is shown on the graph.

    The **+** button lets you quickly create a new apiary note. Anywhere you see this button, you can add a new entry to your logbook.

2. View current weather conditions and forecasts.
3. Review apiary notes.
4. View alerts for the selected apiary.
6. Access plants of your apiary and phenological dates registered over time
5. Enter new plant phenology observations 

![Apiaries plants](../assets/40_beesApp.assets/Apiary_plants905px.png#mediumImg)



## HIVES Tab

The Hives tab provides a quick overview of every hive within the selected apiary.

![Hives TAB](../assets/40_beesApp.assets/Hives1.png#largeImg)

Across the top, each hive displays:

- Estimated brood level
- Total hive weight
- Hive fitness indicator
- Alert indicator (red badge) when attention is required

![Hives TAB detail](../assets/40_beesApp.assets/Hives_tab_square_detail2.jpg)

Selecting a hive updates the graphs below.

1. **Productivity** shows daily and cumulative weight changes after removing beekeeper actions such as adding or removing supers.
2. **Brood** estimates brood production using internal hive temperature and local weather.
3. **Alerts** highlight conditions requiring attention. Alert settings are configured in MyBroodMinder under **Configure → Alerts**.

![Hives TAB 2](../assets/40_beesApp.assets/Hives2.png#largeImg)

The integrated note system provides a complete digital hive logbook and powers inspection workflows.

Inspection notes can include predefined tags, making it easier to track hive management activities over time.

**Queen Minder** is fully integrated into inspection workflows, allowing queen-related observations and management activities to be recorded alongside inspection notes.

1. Hive notes appear here.
2. Press **+** to create a new note.
3. Notes can be applied to one or multiple hives simultaneously.

!!! tip
    Notes support voice dictation, making inspections faster while wearing gloves or working in the apiary.


## MANAGE Tab

The **Manage** tab is used to synchronize apiaries, configure devices, and organize apiaries and hives.

A MyBroodMinder account (Free or Premium) is required because your hive configuration is stored securely in the cloud.

![Manage TAB](../assets/40_beesApp.assets/Manage.png#largeImg)

1. Displays all hives and their current sensor readings.

    Selecting a hive reveals detailed device information.

    The **Sync** button synchronizes every device in the selected apiary.

2. The **...** beside the apiary lets you create additional apiaries or hives.
3. The **...** beside each hive provides hive management actions.
4. The **...** beside a device allows you to move it to another hive or configure it.

!!! tip
    If hives are widely separated, syncing one hive at a time is often faster. Start synchronization while standing near each hive, then move to the next. Selecting the sync status provides detailed synchronization progress.


## DEVICES Tab

The Devices tab gives full control of your BroodMinder hardware.

Devices shown include:

- Devices in your MyBroodMinder inventory
- Nearby Bluetooth devices
- New devices available to claim
- Devices owned by another user (displayed accordingly)

When nearby, current sensor readings such as temperature, battery level, and weight are displayed.

Tap any warning icon to learn about battery, firmware, or other device issues.

Individual devices can be synchronized from the **...** menu.

![Devices TAB](../assets/40_beesApp.assets/Devices.png#largeImg)

!!! tip
    Use the filter button to display only nearby devices. Pull down to refresh the list and verify Bluetooth communication with each BroodMinder device.


### Advanced Device Management

To access detailed information about a sensor, open the **Devices** list in the Bees app, tap the `...` menu next to the device, and select `Show details`.

![Devices TAB](../assets/40_beesApp.assets/device_details.jpg#mediumImg)


The **Device Details** screen displays information about your sensor. From there, tap the `...` menu in the top-right corner to access advanced device management options:

![Devices TAB](../assets/40_beesApp.assets/device_settings.jpg#mediumImg)

- **Sync:** Manually synchronize the device to retrieve its latest data. This is another convenient way to trigger synchronization.

- **Set Rate:** Change the sensor's measurement interval from the default **1 hour** to **15 minutes** or **5 minutes** for more detailed monitoring. Keep in mind that higher sampling rates increase battery consumption and memory usage.

- **Clear Device Log:** Erase all measurements stored in the sensor's internal memory. **⚠️ Always synchronize your device before using this option**, as any unsynchronized data will be permanently lost.

- **Troubleshooting:** Access diagnostic tools to help investigate technical issues, typically under the guidance of BroodMinder Support.

- **Delete Local Data:** Remove the device's data stored locally on your smartphone. This does not erase the sensor's internal memory or data already uploaded to the cloud.

- **Battery Saver Info:** View information about the device's battery-saving mode and how it affects operation.

- **Upload Local Data:** Manually upload data stored on your smartphone to the BroodMinder cloud. This can be useful if you collected sensor readings while your phone had no internet connection. **Under normal circumstances, no action is needed**, as the app automatically uploads your data when connectivity is available.

!!! tip "For everyday use"
    Most users will never need these advanced options. The Bees app handles data collection, synchronization, and cloud uploads automatically. Use these settings only when you need to adjust measurement frequency, manage stored data, or troubleshoot a device.

---

## USER SETTINGS Tab

The Settings tab allows you to customize the BEES app.

It displays your account information together with configurable application options.

Firmware updates can be enabled by turning on **Show available firmware updates**.

This option is normally disabled unless firmware updates are available. 

![Settings TAB](../assets/40_beesApp.assets/Settings.png#largeImg)


### Regional settings

The **Regional settings** page lets you customize how information is displayed throughout BeesApp. From here you can change:

- **Timezone** – Select the time zone used for timestamps and data visualization.
- **Units** – Choose between **Metric** (°C, kg) and **Imperial** (°F, lb).
- **Language** – Select your preferred interface language.

Access this page from **User Settings** by tapping the `...` menu in the upper-right corner and selecting **Edit Preferences**.

![Regional Settings](../assets/40_beesApp.assets/regional.jpg)

!!! tip "Shared across your BroodMinder account"
    Your regional preferences are synchronized with your **mybroodminder.com** account. You can edit them either in BeesApp or on the **[mybroodminder.com User Settings](https://mybroodminder.com/app/settings)** page. Changes made in one place are automatically applied everywhere, so you only need to update them once.

In the same `...` menu, you can also:

- **Log Out** to sign in with a different account.
- Open **Troubleshooting** tools.
- **Delete Account** if you wish to permanently remove your BroodMinder account.
---

### Battery Saver

We recommend watching the Battery Saver video together with the notes below to fully understand how the feature works.

Battery Saver extends battery life by reducing Bluetooth advertising and swarm detection activity when appropriate.

There are two primary methods:

- Devices connected to a SubHub, Cellular, WiFi, or LoRa gateway can significantly reduce Bluetooth advertising.
- Swarm detection can be limited to seasons and times of day when swarming is most likely.

If supported, device firmware can be updated directly from the BEES app.

1. Open **Enable/Disable Battery Saver**.
2. Nearby supported devices are automatically detected.
3. Configure Battery Saver settings appropriate for your installation.
4. Press **Enable/Update** to apply the configuration.
5. Press **Disable** to return devices to normal operation.

!!! tip
    Devices must be within Bluetooth range to configure Battery Saver settings.

Here are more details for the interested student.

BroodMinder -T2 and -TH2 devices transmit their current condition via "advertising pulses" every 5 seconds. Transmitting this data 24/7 is the major energy use for the system. If you have a hub in the apiary, it "listens" for these pulses every 10 minutes. If the data is only changing once per hour, then we only need to have the devices advertise for 10 minutes per hour extending battery life for 12-13 months.

The -T2 and -TH2 read  data every 60 seconds and watch for temperature events (swarms). This is the next largest energy consumption. When not detecting events, one hour sampling is adequate. So, by limiting the time one minute data is collected to the time swarms are likely, we can extend the life much longer. For example, battery life for T2/Th2 is 5.6 years if we only detect from May-August and from 9am to 4pm and have a hub present.

BeeDars also benefit from limiting swarm detection. While watching for swarms, the radar samples for 30 seconds in order to get an average and more accurate value. at night we can reduce this to 3 seconds and still see activity, but save a lot of energy.

Our weight scale devices transmit adverting pulses every one second. With a hub available, we reduce that to every 5 seconds and extend the battery life from 2 to 8 years for the -W and from 5 to 20 years for the W3.


## SubHub Devices

SubHub devices continuously listen for nearby BroodMinder sensors.

Selecting the **...** menu beside a SubHub opens additional management options.

![SubHub](../assets/40_beesApp.assets/subhub_devices.png#largeImg)

### SubHub Details

This page allows you to:

- Synchronize all collected data
- View live sensor information

![SubHub Details](../assets/40_beesApp.assets/subhub_details.png#largeImg)

### SubHub Show All Devices

This screen displays every Bluetooth device currently detected by the SubHub.

By disabling **BroodMinder Devices Only**, you can view all Bluetooth Low Energy (BLE) devices within range.

![SubHub Devices](../assets/40_beesApp.assets/subhub_show.png#largeImg)

!!! tip
    This page is especially useful when positioning a SubHub for maximum coverage. It lets you verify exactly which devices are being received before permanently installing the gateway.