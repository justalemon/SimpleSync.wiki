# Time

## /time

* Parameters:
  * This command does not take any parameters.

Shows the current time. This command can be used with all of the Sync modes.

## /time \<hhmm\>

* Parameters:
  * hhmm (string): The time to set in the format HH:MM.

Sets the specified time for all of the users. Does nothing if the Sync Mode is set to Real.

## /time \<h\>

* Parameters:
  * hours (int): The hours to set.

Sets the specified time for all of the users. Does nothing if the Sync Mode is set to Real.

## /time \<h\> \<m\>

* Parameters:
  * hours (int): The hours to set.
  * minutes (int): The minutes to set.

Sets the specified time for all of the users. Does nothing if the Sync Mode is set to Real.

## /timezones

* Parameters:
  * This command does not take any parameters.

Shows all of the Time Zones allowed for your server instance. To use one of the listed timezones, you need to use the text before the dash with double quotes (for example, to use Tokyo Standard Time - (UTC+09:00) Osaka, Sapporo, Tokyo you need to enter "Tokyo Standard Time").

## /timezone

* Parameters:
  * This command does not take any parameters.

Shows the Timezone used for Real Time synchronization.

## /timezone \<tz\>

* Parameters:
  * tz (string): The Time Zone to set.

Sets a specific Time Zone for Real Time synchronization. You can use the /timezones command to list all of the allowed TZs. Make sure that you use double quotes to escape the text, otherwise only the first word will be detected by the command (for example, /timezone "Tokyo Standard Time").

## /gametimer

* Parameters:
  * This command does not take any parameters.

Shows the current value of the Internal Game Timer.

## /timemode

* Parameters:
  * This command does not take any parameters.

Shows the current Time Synchronization Mode.

## /timemode \<mode\>

* Parameters:
  * mode (string): The mode to set.

Changes the Time Sync Mode to the one specified. Allowed values are 0 (Dynamic), 1 (Static) and 2 (Real).

# Weather

## /weather

* Parameters:
  * This command does not take any parameters.

Shows the current weather. This command can be used with all of the Sync modes.

## /weather \<new\>

* Parameters:
  * new (string): The weather to set.

Sets the specified weather for all of the users. Does nothing if the Sync Mode is set to Real or there is a transition in progress.

## /weathermode

* Parameters:
  * This command does not take any parameters.

Shows the current Weather Synchronization Mode.

## /weathermode \<mode\>

* Parameters:
  * mode (string): The mode to set.

Changes the Weather Sync Mode to the one specified. Allowed values are 0 (Dynamic), 1 (Static) and 2 (Real).

# Lights

## /lights

* Parameters:
  * This command does not take any parameters.

Shows the current activation of the Artificial Lights.

## /lights \<activation\>

* Parameters:
  * activation (bool): If the Artificial Lights should be Enabled Or Disabled.

Turns the Artificial Lights On or Off.

## /lightsmode

* Parameters:
  * This command does not take any parameters.

Shows the current Lights Synchronization Mode.

Introduced in version 1.2.

## /lightsmode \<mode\>

* Parameters:
  * mode (string): The mode to set.

Changes the Lights Sync Mode to the one specified. Allowed values are 0 (Dynamic), 1 (Static) and 2 (Real).

Introduced in version 1.2.
