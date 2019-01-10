# Logs

Log files locations:

* System Log Folder: /var/log
* System Log: /var/log/system.log
* Mac Analytics Data: /var/log/DiagnosticMessages
* System Application Logs: /Library/Logs
* System Reports: /Library/Logs/DiagnosticReports
* User Application Logs: ~/Library/Logs
* User Reports: ~/Library/Logs/DiagnosticReports

_Console_ is the app to view logs.

***

# Power management

Power management is done by `System Preferences > Energy Saver` but advanced power management settings can be manipulated only by `pmset` command line tool. All changes made through `pmset` are done per-system, not per-user so it must be run as root in order to modify any settings.

```sh
pmset -g # current settings
pmset -g custom # settings for all power sources
pmset -g pslog # power source (e.g. battery) logs
pmset -g log # full power management log
```

## Sleep/hibernation

https://support.apple.com/en-gb/HT202824

There are following modes:
* Apple menu () > Sleep - puts computer into **Sleep** mode (lower power consumption, CPU in low-power mode, etc.)
* After being in sleep mode for 3 hours it enters **Standby** mode where it writes session to SSD disk and powers down some components.
* If computer is idle for long time or battery runs low it will enter **Safe Sleep** mode where memory content is wrote to disk and computer is powered down.