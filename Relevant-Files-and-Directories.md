Relevant files and directories:
===============================

For our installation example, the following files are installed:

`C:\users\steamuser\AppData\Roaming\untapped-companion\config.json` is the configuration file. We seed this file with Linux specific options that allow this client to run on the platform. This file is read by the application at startup and managed by the client when you make changes to your settings so we only seed it and ignore after that.

`C:\users\steamuser\AppData\Local\Programs\untapped-companion` contains the `Untapped.gg Companion.exe` binary.

`C:\users\steamuser\AppData\Local\untapped-companion-updater\package.7z` is automatically extracted by the client during installation.

`C:\users\steamuser\AppData\Roaming\untapped-companion\log.log` is the application's log file.

The root directory of all of these can be accessed via the host through `~/.var/app/com.valvesoftware.Steam/.local/share/Steam/steamapps/compatdata/2141910/pfx/drive_c/users/steamuser/AppData/`

After logging in, the client installs a number of registry keys. Some interesting ones are:

* `Software\\HearthSim\\Common`
* `Software\\Wine\\Credential Manager\\Generic: Untapped Companion`

Discovery of the MTGA `Player.log` is done through the following minified logic in the companion source:
```
if("win32"===process.platform)
    return k.a.join(d.app.getPath("home"),"AppData/LocalLow/Wizards Of The Coast/MTGA/Player.log");
if("darwin"===process.platform)
    return k.a.join(d.app.getPath("home"),"/Library/Logs/Wizards Of The Coast/MTGA/Player.log");
```
