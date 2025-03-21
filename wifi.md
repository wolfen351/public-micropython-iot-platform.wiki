The `wifi` module is designed to expose the functionality of the built in wifi to the Web UI, so that the wifi details can be configured. It also runs a captive AP portal if there is no wifi configured, or the board is unable to reach the configured wifi. It also runs the OTA process on startup and when commanded by the ui or a mqtt command.

# UI

The wifi ui is provided by the system module. It looks like this:

![image](https://github.com/user-attachments/assets/58921f30-f227-4808-8b56-9ec35f4ae58b)

The configuration screen looks like this:

![image](https://github.com/user-attachments/assets/a006b43d-4abb-4d05-9dc8-1529131246f1)


# Hardware / Pinout

This is base functionality of most ESP boards.

# Configuration

This module is configured by the web ui.

![image](https://github.com/user-attachments/assets/a006b43d-4abb-4d05-9dc8-1529131246f1)

The configuration info is stored in prefs.json in the section wifi:

    "wifi": {
       "ssid": "yourssid",
       "password": "yourpassword"
    }

# Telemetry provided


# Telemetry consumed


# Commands provided

This module does not provide any commands to other modules. It only provides telemetry about the button state.

# Commands consumed

This module does not consume any commands from other modules.