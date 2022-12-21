Did you knew that you could sync the time of your server to a real location like Sacramento, California or Santiago, Chile with SimpleSync? Is a really good and handy feature, specially for those hardcore RP servers. You just need to do a couple of steps.

## Getting the timezone of your location

First, you need to know the exact timezone of your target city or country. A good way to know this is by going to [timeandate.com](https://www.timeanddate.com), searching for your target city or country and looking where it says "Time Zone" in a green rectangle. In this case for Santiago, is **CLST (Chile Summer Time)**.

![image](https://user-images.githubusercontent.com/11861253/208803016-107c86f6-bb6a-48aa-ac65-dfcf96a168c0.png)


## Getting the System-specific timezone

With SimpleSync running on your server, run the `timezone` command in the console. You will get a different output depending if you are on Windows or Linux.

Now, you need to compare the output of the previous command with the timezone or city that you desire. For **Santiago, Chile** as the city and **Chile Summer Time** as the Timezone, they would be the following:

```
// For Windows:
[   script:simplesync] Pacific SA Standard Time - (UTC-04:00) Santiago
// For Linux:
[   script:simplesync] America/Santiago - America/Santiago
```

The text that you need to set as the timezone for SimpleSync is the text before the dash. In this case, **Pacific SA Standard Time** for Windows and **America/Santiago** for Linux.

## Configuring SimpleSync

Now is time to change the settings in SimpleSync. To change the settings for the current session, run the `/timemode <mode>` command to set the mode and `/timezone <tz>` to set the actual timezone.

In this case, to set the time synchronization to Real Time (2) and the timezone that corresponds to Santiago, Chile, use the following commands:

```
cfx> timemode 2
[   script:simplesync] The synchronization mode is set to Real
cfx> timezone America/Santiago
[   script:simplesync] The Time Zone was set to America/Santiago!
```

Remember that the timezone is case sensitive and system specific!

If your timezone has spaces, place it between a pair of double quotes, like this:

```
cfx> timezone "Pacific SA Standard Time"
[   script:simplesync] The Time Zone was set to Pacific SA Standard Time!
```

## Setting it in your configuration

Right now, the timezone changes will only be applied during the current session. This means that it will only work until the server is restarted.

To apply the settings every time the server is started, set the convars in your server configuration file (usually called **server.cfg**).

```
set simplesync_modetime 2
set simplesync_timezone "Pacific SA Standard Time"
```

Please note that this set of commands need to be set **BEFORE** the line that starts the resource (either `start simplesync` or `ensure simplesync`).
