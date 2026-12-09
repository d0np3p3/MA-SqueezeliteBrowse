# TODO

Ideas for later. The code that is done is in the pull requests of the server fork; these are not started, or are parked.

## To check on Lyrion

Questions to go through with a device connected to Lyrion, to compare with what the provider does.

- **Browsing a streaming service directly.** The menus list the Music Assistant library only (`library_items()`), and Search All searches the library. On Lyrion a streaming service such as Tidal has its own menu (My Apps or the service's plugin) to search it and browse its catalogue. Check: where does Lyrion put it, what does a favourite artist show there (all of the artist's albums on the service, or only the ones in the library), and does Search also find what is only on the service? With Music Assistant this would go through the provider's own endpoints (artist albums capped at 100 releases, see the usage policy in the server's CLAUDE.md), never by walking the catalogue.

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

## Boom and the other Squeezebox players without SqueezePlay

- **Display on by default.** The server draws the whole display of a Boom (and a Squeezebox 2/3, Classic, Transporter). The player setting Display is off by default, so Music Assistant sends nothing and a Boom stays on "Connecting to…". Turn it on by default for the players that report a display.
- **Menus.** Lyrion draws these players' menus on the server (`Slim::Buttons`); Music Assistant has none, so a Boom is played from the Music Assistant app, Home Assistant, its preset buttons and volume knob.
- **Alarms of a Boom.** Lyrion rings a Boom's alarms from the server; `ALARM_MODELS` lists the Boom with the devices that ring by themselves. Check.

## Fun

- **Messages on the display** from Home Assistant ("Washing machine done", with the doorbell camera's picture through HA Extras): Lyrion's `display` / `showbriefly` commands, which Home Assistant's Squeezebox integration can send.
- **Falling asleep to a sound:** rain or surf from Sounds & Effects for 30 minutes, fading out, then off. The device's sleep timer asks the server (`sleep`), which Music Assistant does not answer yet.
- **Volume limit** per player, for a child's radio.
- **Kids' menu:** a player that shows only chosen playlists, audiobooks and stations, with no search or settings.
- **Preset buttons that run Home Assistant scenes** (held button 6: "lights off"), as Lyrion's KidsPlay plugin did.
- **Music quiz** with Music Assistant's quiz provider: a song plays, the wheel picks one of four answers.
- **Family photos as screensaver** from a Home Assistant or Immich album, through the device's Image Viewer.

Ideas that need no code, only Home Assistant automations: a sunrise alarm (the integration's "alarm active" sensor dims the light up while birdsong from Sounds & Effects plays), announcements on all players, a spoken low-battery warning from the battery that the Device status applet reports, and all players in one sync group for a party.
