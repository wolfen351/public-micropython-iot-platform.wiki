The `builtin_button` module is designed to expose the functionality in the built in button on many of these development boards like the S2 Mini. It sends the fact that the button is pressed as telemetry.

# UI

# Hardware / Pinout



# Configuration

At the moment there are no config options for this module. All the pins are hardcoded. 

# Telemetry provided

The main point of this module is to provide telemetry about what the user's preference is on `ac_mode` and `ac_setpoint`. It provides these as telemetry on each cycle.

    def getTelemetry(self):
        telemetry = {
            "ac_mode": self.mode,
            "ac_setpoint": self.setpoint
        }
        return telemetry

# Telemetry consumed

This module consumes no telemetry from other modules.

# Commands provided

This module does not provide any commands to other modules. It only provides telemetry about the internal state.

# Commands consumed

This module processes commands to allow the user to update the ac information via another interface (e.g. Home Assistant). The commands supported are:

* `/current_temp/<number>` - This updates the "current" temperature display on the UI. The number is a string representation like /current_temp/13.5
* `/ac_mode/<mode>` - This updates the mode, and moves the green line on the UI to the relevant mode. Supported modes: `OFF`, `HEAT`, `DRY`, `COOL`
* `/ac_setpoint/<number>` - This updates the "selected" temperature display on the UI. The number is a string representation like /ac_setpoint/13.5