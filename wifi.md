The  module handles the built-in Wi-Fi functionality of ESP-based boards. It integrates with the Web UI for configuration and management. Additionally, it supports a captive AP (Access Point) portal and runs OTA (Over-The-Air) updates when triggered.

# Features

* Wi-Fi Configuration: Exposes Wi-Fi details for configuration through the Web UI.
* Captive Portal: Automatically activates if no Wi-Fi is configured or if the board cannot connect to the configured network
* OTA Updates: Executes OTA processes during startup or when triggered by the UI or MQTT commands.



# UI

The wifi ui is provided by the system module. It looks like this:

![image](https://github.com/user-attachments/assets/58921f30-f227-4808-8b56-9ec35f4ae58b)

The configuration screen looks like this:

![image](https://github.com/user-attachments/assets/a006b43d-4abb-4d05-9dc8-1529131246f1)


# Hardware / Pinout

The module leverages the built-in Wi-Fi capabilities found on most ESP-based boards.

# Configuration

The  module can be configured through the Web UI. These configuration parameters are stored in the `prefs.json` file under the `wifi` section. Below is the list of configurable parameters along with their default values:

    "wifi": {
       "ssid": "yourssid",           // Wi-Fi SSID (default: self.defaultSSID)
       "password": "yourpassword",   // Wi-Fi password (default: self.defaultPassword)
       "type": "DHCP",               // Connection type ("DHCP" or "Static", default: "DHCP")
       "ip": "",                     // Static IP address (default: empty)
       "netmask": "",                // Netmask for static IP (default: empty)
       "gateway": ""                 // Gateway address for static IP (default: empty)
    }

This module is configured by the web ui.

![image](https://github.com/user-attachments/assets/a006b43d-4abb-4d05-9dc8-1529131246f1)





# Telemetry provided


# Telemetry consumed


# Commands provided

This module does not provide any commands to other modules. It only provides telemetry about the button state.

# Commands consumed

This module does not consume any commands from other modules.