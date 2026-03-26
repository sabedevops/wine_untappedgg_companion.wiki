Installation Help:
=======================

The repo README covers an installation that:

* uses flatpak to install Steam
* runs games via proton
* installs verbs in the proton managed WINE prefix using protontricks.

Some other scenarios might include:

* Steam installed via package manager
* Running games directly via WINE, using "Add Non-Steam Game" in Steam
* Installing the verb directly to a WINE prefix via winetricks
* Using a gaming distribution packaged Steam (e.g. Bazzite et al.)

Each scenario implies a modest modification to the instructions. A few notes are made here, but you must extrapolate them to fit your environment. 

In general, only two steps really matter:

1) Installing the verb to the right WINE prefix, whether it's a proton managed prefix using `protontricks`, or a vanilla prefix using `winetricks`.
1) Setting the path correctly to the `Untapped.gg Companion.exe` for the `PROTON_REMOTE_DEBUG_CMD`

Some tips:
==========

* `protontricks` is really just running `winetricks` under the hood. You can just install the verb to your prefix using `winetricks` customized for your setup

`WINEPREFIX='${YOUR_WINEPREFIX}' winetricks ./untappedgg_companion.verb`

* The `PROTON_REMOTE_DEBUG_CMD` is a canonicalized unix path of the Untapped.gg Companion executable with the following template:

`%WINEPREFIX%/%LOCALAPPDATA%/Programs/untapped-companion/Untapped.gg\ Companion.exe`

* The [gather_proton_cmd.sh](https://github.com/sabedevops/wine_untappedgg_companion/blob/master/untappedgg_companion.verb) script shows an example of how to gather and canonicalize those values when running `protontricks`.

* If installing using `wintericks`, you can launch `winetricks shell`

```bash
WINEPREFIX="${YOUR_WINEPREFIX}" winetricks shell

# You may want to run `reset` if your terminal gets confused
reset

wine cmd.exe /c echo %LOCALAPPDATA%
```

* You may also wish to gather `%APPDATA%` if you need to change the rendered config file:

```bash
wine cmd.ext /c echo %APPDATA%
```

The config will be in a canonicalized path of:

`%WINEPREFIX%/%APPDATA%/untapped-companion/config.json`

Protontricks permissions:
=========================

If running flatpak in one of these scenarios, you may need to grant `protontricks` access to your Steam folder.

`flatpak override --user --filesystem=/path/to/Steam/ com.github.Matoking.protontricks`

Some common Steam folder locations include:

* `~/.var/app/com.valvesoftware.Steam/.local/share/Steam`
* `~/.local/share/Steam`
* `~/.steam/steam`
