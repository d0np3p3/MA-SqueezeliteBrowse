# TODO

Ideas for later. The code that is done is in the pull requests of the server fork; these are not started, or are parked.

## Parked

- **Community firmware through Music Assistant.** Offer Ralph Irving's firmware (stable or beta) to Radio, Touch and Controller as Lyrion's Community Firmware plugin does: answer `firmwareupgrade`, fetch `<machine>.version`, the `.bin` and its `.sha`, check the SHA1 and serve it at `/firmware/<file>`. Written and tested, not tried on a device: branch `claude/community-firmware-update` of the server fork. Until then the README describes the update through Lyrion.

## Squeezebox Boom and Classic

- **Bass and treble** for the Boom: Lyrion sends them to the Boom's tone chip (`Slim/Player/Boom.pm`, `sendTone`, 0 to 23). Home Assistant's Squeezebox integration has buttons for them (`button bass_up` and so on) that do nothing with Music Assistant. A Radio, Touch or Controller has no tone control.
- **Auto Dim Display** and **Track Scanner** (Lyrion plugins): for the Boom and the Classic only; a Radio dims its display itself.
- **Brightness** from Home Assistant (`button brightness_up` / `brightness_down`): find out what Lyrion does for a SqueezePlay device.

## Device

- **Applets from the Lyrion repositories in the Applet Installer.** The provider answers `jiveapplets` with its own applets only. Lyrion's repositories also list applets for the devices (Custom Clock, Dark Flat Skin, Line-In Button, Settings Remover and more); the provider could offer them too, with extra repositories in its settings. Some need a helper plugin on the server for more than their basics.
- **Customize device** (Lyrion's JiveExtras plugin): wallpapers and sound effects the device asks the server for (`jivewallpapers`, `jivesounds`), which Music Assistant does not answer yet.
- **PowerSave**: switch a player off after a time without playing.

## Server version and alarms

- **Server version.** aioslimproto reports `7.999.999` (discovery `VERS`, `serverstatus`), so the firmware's alarm popup leaves out Dismiss (it needs a server newer than 9.1.0). Back already keeps the music playing. Needs a change in aioslimproto; check other clients first.
- **Time zone of the device for alarms.** The firmware sends `playerpref timezone <Olson name>`; alarms are computed in the time zone of the Home Assistant host.
