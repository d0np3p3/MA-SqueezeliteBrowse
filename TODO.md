# TODO

Ideas for later. The code that is done is in the pull requests of the server fork; these are not started, or are parked.

## To check on Lyrion

Questions to go through with a device connected to Lyrion, to compare with what the provider does.

- **Browsing a streaming service directly.** The menus list the Music Assistant library only (`library_items()`), and Search All searches the library. On Lyrion a streaming service such as Tidal has its own menu (My Apps or the service's plugin) to search it and browse its catalogue. Check: where does Lyrion put it, what does a favourite artist show there (all of the artist's albums on the service, or only the ones in the library), and does Search also find what is only on the service? With Music Assistant this would go through the provider's own endpoints (artist albums capped at 100 releases, see the usage policy in the server's CLAUDE.md), never by walking the catalogue. Lyrion had these app menus first; taking favourites into the own library came later.

## Home Assistant without the Lyrion integration

- **HA Extras the other way round.** HA Extras uses Music Assistant's Home Assistant plugin and its login, so it needs no token of its own (luna-clockd needs the ESPHome key and a Home Assistant token for its values). The same connection can also send to Home Assistant: events (`fire_event`, an alarm going off, snoozed, stopped) and actions (`call_service`), with no ESPHome emulation. Quicker than the ESPHome device, but automations then listen for events instead of reading entities. Through the ESPHome device instead, Home Assistant would send the states a device subscribes to (the weather, for example) and run the actions it asks for ("Allow the device to perform Home Assistant actions"), with no login at all; camera pictures would still come through the plugin's login.
- **Wake-up light on the display.** Before an alarm the radio's own display brightens slowly, from dark to full, with sunrise colours, until the alarm rings. A small applet of our own on the device (as the Device status applet is), so that it works from the radio's own alarm timer with Wi-Fi off. A lamp in the room can follow through Home Assistant and the `next_alarm` sensor (see ESPHome device below).
- **Screensaver with photos** from Home Assistant: an Immich album (Home Assistant's Immich integration) or a media folder, shown by the device's Image Viewer as the HA Extras cameras and dashboards are now. A dashboard already works today through a screenshot service (see HA Extras in the README).
- **Display Off** ([LMS-Community/applet-DisplayOff](https://github.com/LMS-Community/applet-DisplayOff), BSD 3-Clause, by Triode): a screensaver that switches the display off and stops drawing it, for "when playing" or "when off", so the radio uses less power and stays cool. Offer it in the Applet Installer (see Applets from the Lyrion repositories below).
- **Weather** from a Home Assistant weather entity, beyond the symbol of the Home Assistant Clock screensaver (done, see the README): as an app under My Apps (now and the next days, with icons), and as a screensaver with the clock, drawn on the server as a picture (HA Extras already draws pictures with Pillow).

## ESPHome device: everything Music Assistant does not manage

Music Assistant manages the music: playing, the queue, volume, grouping, and it shows each device as a media player in Home Assistant through its own integration. Everything else a Squeezebox can do has no place there today and goes through Home Assistant's Squeezebox integration, which is meant for Lyrion. The plan is one ESPHome device per Squeezebox for all of that, so the Squeezebox integration is no longer needed.

**The device as an ESPHome device in Home Assistant.** As TECHO5 (Echo Show) and luna-clockd (Lenovo Smart Clock Essential) do: the provider answers the ESPHome native API for each device (mDNS `_esphomelib._tcp`, port 6053 and up, Noise encryption with a key shown in the player's settings), and Home Assistant finds it under ESPHome. Then the Lyrion integration in Home Assistant is no longer needed for the alarms, the display and the sleep timer. The names follow the two projects, so one automation fits all three kinds of device:
  - the next alarm as the Home Assistant Companion app for Android reports it: `sensor.<device>_next_alarm`, a timestamp sensor with the attributes `Local Time`, `Package` and `Time in Milliseconds`. Many wake-up light blueprints read that sensor, so they then work with a Squeezebox as they do with a phone
  - alarms, set and rung on the device as now (they ring with Wi-Fi off): the actions `set_alarm` (`time`, `days`: `once`, `daily`, `weekdays`, `weekends` or `mon,wed,fri`, `label`), `switch_alarm`, `delete_alarm`, `list_alarms` as luna-clockd has them, and `sounding`, `alarm_sounding`, `sounding_what` and the next alarm as TECHO5 has them
  - **an alarm that follows the phone**: one alarm of the radio, marked "follows", takes its time from a phone's `sensor.<phone>_next_alarm` (or an `input_datetime`, as TECHO5's `alarms_follow`). Only phone to radio, only that one alarm: the radio's other alarms stay its own, and the radio reports all of its alarms in its own `next_alarm`, which nothing writes back, so the two never overwrite each other. The time is on the radio before the night, so it rings with Wi-Fi off too. Changing the following alarm on the radio unties it from the phone (shown on the alarm's screen). The phone reports only its next alarm, so the radio gets a one-off alarm that is moved each time the phone's next alarm changes; a phone alarm switched off moves it on or clears it.
  - `show_text` and `clear_text` for the display, as luna-clockd
  - a do-not-disturb switch that never silences an alarm, as luna-clockd
  - the sleep timer and a sound to fall asleep to (neither project has them in Home Assistant)
  - battery, Wi-Fi and memory from the Device status applet
  - later one Home Assistant blueprint for the alarms of all three (luna-clockd has one: `docs/blueprints/clockd_alarms.yaml`)
  - Python has no library for the device side: the messages of `aioesphomeapi` and the Noise library it uses can be reused. Not for upstream Music Assistant: a module of its own in the fork.

Also part of the ESPHome device, from the rest of this list:

- **Buttons as events**: a pressed or held button of the device (presets, alarm, a button on the Boom) as an ESPHome event, so an automation can run a scene with it. Takes in "Preset buttons that run Home Assistant scenes" from Fun.
- **The alarm going off, snoozed and stopped** as events, which the morning briefing blueprint then reads instead of the Squeezebox integration's sensors. Takes in "HA Extras the other way round", for the events.
- **Wake-up light**: the device's display brightness as a light entity, and the next alarm for a lamp in the room (see Wake-up light on the display).
- **Display**: brightness (Brightness under Squeezebox Boom and Classic), on and off, and the screensaver in use.
- **Bass and treble of the Boom** as two number entities (see Squeezebox Boom and Classic).
- **PowerSave**: the minutes without playing after which the player switches off, as a number entity (see Device).
- **Time zone of the device** for its alarms, as a sensor, until the alarms follow it (see Server version and alarms).

Stays with Music Assistant: playing, the queue, volume, grouping and the media player entity.

## Big plans

- **Every music service navigable, not only the library.** Tidal, ARD Audiothek, Apple Music and the other providers as menus of their own, as Lyrion's My Apps: their folders, their search, an artist's albums on the service. Music Assistant's own Browse (`mass.music.browse(path)`, the tree its web interface shows under Browse) already gives each provider's folders, paged and cached, through the provider's own endpoints, so the menus are built from that and never walk a catalogue (see the usage policy in the server's CLAUDE.md). Compare with Lyrion first (see To check on Lyrion).
- **Recommended, as on Music Assistant's home page.** An app "Recommended" with the rows Music Assistant's start page shows (new albums, mixes, playlists from the providers), from the same Browse (`recommendations://`). Comes with the plan above: the same menus and the same tap and hold. Lyrion shows these inside each service's app (TIDAL: Featured, My Mix, ...); the provider apps would too.
- **The "Browse as" hint in Favorites says what to do.** Today an anonymous player gets one row: set "Browse as" in the player's settings. Clearer would be a row that names the setting's place in Music Assistant (Settings, Players, the player, Browse as) or opens a short help screen.
- **Two Radios as one stereo pair**, left and right. Music Assistant already has the pieces: a sync group of the two and the player setting Output channels (stereo, left, right, mono; an advanced setting of each player). First try that as it is. Then make it one device: a Stereo pair setting that groups the two and sets the channels, either volume knob turns the volume of both, and both show the same Now Playing.

- **The morning briefing as a plugin of its own.** The briefing (in the fork's squeezelite provider today) is not about Squeezeboxes: the TECHO5 part only listens to a Home Assistant event and speaks on any Music Assistant player. As a Music Assistant plugin provider of its own (in the fork) it would work for every player, and the squeezelite provider would keep only the part that knows a Squeezebox alarm was turned off, which it announces as an event the plugin listens to. The plugin gets its own settings: which players, what is said (time, weather, appointments, later news or the day's waste collection), and its triggers: a Squeezebox alarm turned off, a TECHO5 alarm stopped, the time of a phone's `sensor.<phone>_next_alarm`, or a Home Assistant action that starts it by hand. Move the two config keys over with a migration (player `morning_briefing`, provider `techo5_morning_briefing`). The first step is done without code: the blueprint `blueprints/morning_briefing.yaml` gives the briefing for a Squeezebox and a TECHO5 device on any speaker. If it holds up, the provider's own briefing can go instead of becoming a plugin.

## Parked

- **Community firmware through Music Assistant.** Offer Ralph Irving's firmware (stable or beta) to Radio, Touch and Controller as Lyrion's Community Firmware plugin does: answer `firmwareupgrade`, fetch `<machine>.version`, the `.bin` and its `.sha`, check the SHA1 and serve it at `/firmware/<file>`. Dropped for now: the player settings of a Radio or Touch point to the community firmware and the README describes the update through Lyrion. The code that was written for it (branch `claude/community-firmware-update` of the server fork, never tried on a device) is deleted.

## Squeezebox Boom and Classic

- **Bass and treble** for the Boom: Lyrion sends them to the Boom's tone chip (`Slim/Player/Boom.pm`, `sendTone`, 0 to 23). Home Assistant's Squeezebox integration has buttons for them (`button bass_up` and so on) that do nothing with Music Assistant. A Radio, Touch or Controller has no tone control.
- **Auto Dim Display** and **Track Scanner** (Lyrion plugins): for the Boom and the Classic only; a Radio dims its display itself.
- **Brightness** from Home Assistant (`button brightness_up` / `brightness_down`): find out what Lyrion does for a SqueezePlay device.

## Device

- **Applets from the Lyrion repositories in the Applet Installer.** The provider answers `jiveapplets` with its own applets only. Lyrion's repositories also list applets for the devices (Custom Clock, Dark Flat Skin, Line-In Button, Settings Remover and more); the provider could offer them too, with extra repositories in its settings. Some need a helper plugin on the server for more than their basics.
  - Source: `extensions.xml` of `LMS-Community/lms-plugin-repository` lists 23 applets (and 239 Perl plugins, which only run inside Lyrion). Filter them as Lyrion does: `target` must name the device's machine (`baby` Radio, `fab4` Touch, `jive` Controller; a Boom or Classic has no SqueezePlay and gets none) and its firmware must lie between `minTarget` and `maxTarget`.
  - Pass on only the url and sha of the author's zip: the device downloads it from there, so the provider hosts nothing of theirs. Fetch the index rarely and cache it.
  - Offer only applets checked to work without their Lyrion plugin (a list kept in the provider), and leave out the ones whose download is gone.
  - Ask Lyrion first (LMS-Community, forum): the repository has no license file and each applet belongs to its author.
  - Built for personal use only, not for a PR: branch `claude/gracious-carson-li0km4` of the server fork (`lyrionapplets.py`) reads the index once a day, filters it as above, leaves out InformationScreen and LicenseManager and passes on url and sha only. Not tried on a device yet. A PR waits until a Music Assistant maintainer has asked Lyrion.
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

Done: the sleep timer with falling asleep to a sound, and messages on the display (see the README). A volume limit for a child's radio needs no code: Music Assistant's player setting Maximum volume also holds when the knob is turned.

- **The doorbell camera's picture with a message:** the message shows already; the picture through HA Extras would follow it.

- **Kids' menu:** a player that shows only chosen playlists, audiobooks and stations, with no search or settings.
- **Preset buttons that run Home Assistant scenes** (held button 6: "lights off"), as Lyrion's KidsPlay plugin did.
- **Music quiz** with Music Assistant's quiz provider: a song plays, the wheel picks one of four answers.
- **Family photos as screensaver** from a Home Assistant or Immich album, through the device's Image Viewer.

Ideas that need no code, only Home Assistant automations: a sunrise alarm (the integration's "alarm active" sensor dims the light up while birdsong from Sounds & Effects plays), announcements on all players, a spoken low-battery warning from the battery that the Device status applet reports, and all players in one sync group for a party.
