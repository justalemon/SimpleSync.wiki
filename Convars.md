> Please note that all of the convars need to be set before starting simplesync

# General

## simplesync_debug

* Type: int
* Default: 0

Enables or Disables the debugging messages. A value of 0 means disabled, while anything else means enabled.

# Time

## simplesync_modetime

* Type: int
* Default: 0 (Dynamic)

Sets the Synchronization Mode of the Time. The allowed values are -1 (Disabled), 0 (Dynamic), 1 (Static) and 2 (Real).

**Don't change this convar directly when the script is running. Use the exports getTimeSyncMode and setTimeSyncMode or the /timemode \<mode\> command.**

## simplesync_scale

* Type: int
* Default: 2000

The delay between the bumps of game time (in milliseconds). Only used when the Time Mode is set to Dynamic.

## simplesync_increase

* Type: int
* Default: 1

The minutes that will be added to the game timer in every bump. Only used when the Time Mode is set to Dynamic.

## simplesync_timezone

* Type: string
* Default: "Pacific Standard Time" (Windows), "America/Los_Angeles" (Linux)

The name of a Time Zone for the Real Time Synchronization. Use the /timezones command to get a list of timezones allowed on your server installation.

# Weather

## simplesync_modeweather

* Type: int
* Default: 0 (Dynamic)

Sets the Synchronization Mode of the Weather. The allowed values are -1 (Disabled), 0 (Dynamic), 1 (Static) and 2 (Real).

**Do not change this convar directly when the script is running. Use the exports getWeatherSyncMode and setWeatherSyncMode or the /weathermode \<mode\> command.**

## simplesync_key

* Type: string
* Default: \<empty\>

The OpenWeatherMap API Key used when the Real Weather mode is enabled. Visit https://home.openweathermap.org/api_keys to get a free API Key.

## simplesync_city

* Type: string
* Default: \<empty\>

The name of a city on OpenWeatherMap. Please note that only the first result for that city will be used (you can run a search on https://openweathermap.org/find). Only used when the Weather Mode is set to Real.

## simplesync_transition

* Type: int
* Default: 10000 (10 seconds)

The time that will take a weather switch to complete (in milliseconds). Only used when the Weather Mode is set to Dynamic.

## simplesync_switchmin

* Type: int
* Default: 600000 (10 minutes)

The minimum amount of time between one weather change to another (in milliseconds). Only used when the Weather Mode is set to Dynamic.

## simplesync_switchmax

* Type: int
* Default: 1800000 (30 minutes)

The maximum amount of time between one weather change to another (in milliseconds). Only used when the Weather Mode is set to Dynamic.

# Lights

The synchronization of Lights was introduced in version 1.1.

## simplesync_modelights

* Type: int
* Default: 1 (Static)

Sets the Synchronization Mode of the Lights. The allowed values are -1 (Disabled), 0 (Dynamic), 1 (Static) and 2 (Static).

**Don't change this convar directly when the script is running. Use the exports getLightsSyncMode and setLightsSyncMode or the /lightsmode \<mode\> command.**

## simplesync_lights

* Type: int
* Default: 1 (Static)

Sets the activation of the Artificial lights. You can use 0 to disable the Lights and make a Blackout. Anything other than 0 enables the Lights.

**Don't change this convar directly when the script is running. Call the exports areLightsEnabled and setLights or the /lights \<activation\> command.**

## simplesync_blackoutswitchmin

* Type: int
* Default: 600000 (10 minutes)

The minimum amount of time between blackouts. Only used when the Lights Mode is set to Dynamic.

## simplesync_blackoutswitchmax

* Type: int
* Default: 180000 (3 minutes) on 1.1, 1800000 (30 minutes) on 1.2 and higher

The maximum amount of time between blackouts. Only used when the Lights Mode is set to Dynamic.

## simplesync_blackoutdurationmin

* Type: int
* Default: 600000 (1 minute)

The minimum duration of the blackouts. Only used when the Lights Mode is set to Dynamic.

## simplesync_blackoutdurationmax

* Type: int
* Default: 120000 (2 minutes)

The maximum duration of the blackouts. Only used when the Lights Mode is set to Dynamic.
