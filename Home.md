# Off Duty

Devices you switch off on purpose stop showing as failed.

Home Assistant treats a device you switched off as a broken one. The TV in standby, the printer behind a smart plug and the solar inverter at night each show up as a failed integration, retry their connection and fill the log.

Off Duty knows which devices are off on purpose. While one is off duty, Off Duty unloads its integration: no retries, no errors, nothing shown as failed. When the device should be back, Off Duty sets the integration up again.

It also does the reverse. Mark a freezer plug or a leak sensor as **must stay on**, and you get an alert when it goes missing.

![The Off Duty panel: a freezer that needs attention, two devices off on purpose, one waking up, and four on duty](images/overview.png)

## Start here

| I want to… | Read |
| --- | --- |
| Install it | [Installation](Installation) |
| Add my first device | [Quick start](Quick-Start) |
| Know what it does to my integrations | [How it works](How-It-Works) |
| Choose when a device is off duty | [Rules](Rules) |
| Be told when a freezer or sensor drops out | [Must stay on](Must-Stay-On) |
| Choose who gets alerts | [Alerts and notifications](Alerts-and-Notifications) |
| Switch several devices off while I am away | [Holiday mode](Holiday-Mode) |
| Let Off Duty find devices that need a rule | [Suggestions](Suggestions) |
| Use it in automations and dashboards | [Automation examples](Automation-Examples) |
| Fix something | [Troubleshooting](Troubleshooting) |

## Status

The latest version is on the [releases page](https://github.com/tempus2016/off-duty/releases), with what changed in it. This wiki describes that version.

Off Duty is not in the Marketplace's default catalogue yet, so you add it as a [custom repository](Installation#from-the-marketplace).
