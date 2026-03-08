There are no formal release versions, they are all just dated and git version. This shows at the bottom of the settings web page.

This page is intended to show what I am working on and explain recent charges. So an informal release note. Latest at the top.

New software is normally updated automatically. But there are three levels of release.

1. *Factory* release, this is on `ota.faikout.uk` for normal automatic updates.
2. *Beta* release, more often, tested first, new features - you can set your unit to load *beta* releases.
3. *Test* live builds, this is on `test.revk.uk` and may not be stable, only use if I ask you to by changing `otahost`.

Note that factory and beta releases do not always contain all target types. If you need one built and have means to test, let me know and I'll make a beta for you to test before releasing.

## 2026-01 Beta

- Setting to disable humidity
- Consider invalid `FFFF` values in `GU` response
- Additional note on settings/Faikout (web page) say if HA config has been sent
- Changed S21 poll online/offline logic to handle units that do not like some messages
- HA LED setting control (on `haswitches`)
- Fix bug in recent beta that unsupported messages caused a crash (to upgrade, power Faikout not connected to aircon and then upgrade)
- Improve reporting of HVAC action to HA when using remove sensor and manually overriding mode

## 2026-01-21 Release

- Exponential backoff on protocol errors trying different options.
- Some library changes, and tweaks for C5 builds.
- S21 Additional Wh (energy), now overing outside units, and inside heating and cooling.
- S21 Added current power.
- S21 humidity on some modules thanks to `hedgepigdaniel`.
- New *description* field, used for page title, HA name, and MDNS instance.
- ATE update to test LED using loop back.
- Added a frost protection temp control
- Fix web status showing loopback (was often showing offline
- try to improve web socket issues, not a lot of luck, safari being special

## 2025-12-31 Release

- added `minoutside` setting (in ℃). If outside below this then system powers off
- added `noauto` to suppress auto / heat_cool mode in UI and HA for units with no auto mode
- configurable S21 retries
- tweak layout and text to clarify auto mode controls
- Including MR for I2C support from `nicolas5000`
- setting `noauto` not longer sends HA `heat_cool`
- `nodemand` now does `D7` with `0` regardless. This should have been the case anyway.
- `nodemand` disabled legacy URL for demand. Also handled missing `max_pwr` (defaults 50%).
- Various library updates

## 2025-11-19 Release

- Rename to `Faikout` (means change to one MQTT topic, and some tools as well)
- Changed default `otahost` to `ota.faikout.uk`
- Added summary MQTT humidity, from BLE sensor

## 2025-11 Release

- Report `adv=2/13` and `adv=12/13` combinations on legacy URL
- Build for all processor variants

## 2025-10 Release

- Handle `A` messages responding `C`, and `M`/`V` messages responding `M`/`V` to allow more testing
- Experimental changes to allow sending short `M` and `V` messages - if these are every to be used then code needs more changes
- Factory ATE support code
- Changed default `otahost` to `ota.faikin.uk`

## 2025-09 Release

- ESP IDF 5.5
- Web config edit mqtt port
- Separate `debug` and `s21extra`
- Allow more `nak` before giving up on an S21 message type
- Changed default for `nohourly` to be on, as many units click or beep
- MQTT (clean) shutdown now includes the various status variables, to keep HA happy
- Allow settings by MQTT during startup even for unconfirmed settings (so retained settings can be used on MQTT connect)

## 2025-07-24 Release

- ESP IDF 5.4.2
- Issued for PICO and S3 - plan is only to issue these two from now on
- Testing updated PCB design (new power regulator)

## 2025-07-15 Release

- Clarify `fanstep`, now `fanmode`
- (library) fixed `maxlength` on hex/base32/base64 input boxes (e.g. `bssid`)
- (library) reboot in AP mode settings
- I have updated the logic for flashing with TC2030 - a special cable to loop back tx/rx on latest design boards so we have more testing for shipped boards. Loopback test on startup impacts initial LED colour - normal (non USB non loopback) remains GREEN.

## 2025-06-11 Release

- Handle swing V with no swing H, and change name from `noswingw` to `noswingv`, what was it `w`?!
- Added `noecono` option
- Active scan for name for BLE devices
- Bodging a Gove BLE device (still using silly manufacturer ID)
- WPA2/WPA3 PSK mode now, not just WPA2 PSK
- Retry waiting for S21 reply in case of unexpected resends
- Handle fan settings properly when `RG` code is supported.
- Added `autotopic` and `autopayload` to allow subscribe to reference temperature from external sensor over MQTT

## 2025-05-05 Release

- Show BLE values before BLE device is seen so no refresh needed.
- Basic Faikin controls (not time or BLE select) even when password set - use `nofaikinauto` to hide totally.
- HA not `frequency` class unless `Hz`
- More BT Home V2 BLE formats
- HA config to track memory usage (mainly for debug) (`haram`)
- 80MHz PSRAM in ESP32-S3
- Allow `hadomain` to be blank to make HA link by IP not hostname
- Added `nohourly` to disable hourly S21 poll (apparently some units *beep*!)
- `autoe` overall control for auto mode, which also appears as HA switch
- [Faikin Remote](https://remote.revk.uk/) operation

## 2025-02-22 Release

- Added extra info to settings (SSID, RSSI, etc)
- Possible fix for C3 build GPIO checks
- Hourly S21 `DH1000` poll to allow outside temp to be reported even when power is off
- Report changes in `env` as status changes
- Correct `ble.bat` reporting
- Add `env` to status if remote set
- Work on HA swing modes - slight change if horizontal only (now just on/off)
- GPIO validity check (mainly for C3 build)
- Typo fix on legacy daikin http
- Added `/control` as the main control pages which should work even in AP mode
- Added `ac-target` and `ac-home` in status and HA
- Better handling when settings password is set - i.e. main page no longer allowing settings changes.
- Note the beta s/w config option vanished for a few days in Jan 2025, fixed
- ESP IDF 5.4
- Added `margin` to `control` command
- Tweak HTML source
- Added Reboot button
- Clarify `nofaikinauto` just hides settings
- New icon, and added favicon
- Reboot/save goes back to main page not settings
- Single press on contacts on the back will now reboot - updated so older boards don'y accidentally reboot
- BLE Battery % shown on web

## 2024-11 Release

- Configurable `homeassistant` prefix
- Updated logic for HA config, was being sent before seeing all sensors
- Factory reset on GPIO 21 (pressed 3 times without 3 second gap) - latest boards have GPIO 21 pads on back of board 
- Added - and + buttons on sliders
- Bodge `curr_year_heat` to have kWh as first parameter (not reset every year)
- Add `cmpfreq` to `get_sensor_info`

## 2024-08/09 Release

- Additional HA switches of econo, comfort, etc.
- Finally found S21 for night/quiet mode, so changed to use that - please test and let me know!
- Removed the bodges for `alwaysnight` and `noguessnight` now we have the new message, fallback to *night* if that is what was set still exists if no `RG` message works.
- S21 debug MQTT logs were broken, fixed, and added hex log option
- Latest PCB being tested soon has Rx pull up - this may help with some devices, though I think all Daikin have one. But it may also mean these latest boards work for "loop back" testing again, which will be nice. They will not be for at least 4 months on Amazon as I am just restocking. But happy to do one off [direct sales](https://www.aa.net.uk/etc/circuit-boards/pcb-faikin/) if people need (ideally UK).
- Handle `control` setting `env` and not `target` allowing Faikin auto at the same time.
- Improve "powerful" mode settings on some models.
- New settings tabs
- New settings for certificates
- Improved polling logic

## 2024-08-12 Release

- HA Changed `mode` for `auto` to `heat_cool`.
- Correct S21 temp handing in Dry and Auto mode
- HA Availability
- HA Option for additional switches
- HA Topic change to base state topic (to allow for LWT and availability), HA should cope with change
- HA Option to make fan frequency `rpm` not `Hz`
- HA Option for force 1C steps
- Library fix for wifi passwords over 32 characters long
- Improvements to CN_WIRED (thanks for help on that)

## 2024-06-10 Release

- New `noguessnight` mode which assumes nothing else will set auto when we have set night, so caching night mode
- HA Corrected `action_topic` (broken in last release, sorry)

## 2024-06-07 Release

- Device class energy added (HA)
- Fix DNS for manual IP settings
- new `alwaysquiet` setting that sets night mode not auto
- Library update, `prefix` changed to `topic` e.g. `topiccommand`
- Library update, new `topicgroup` to allow multiple devices to be addressed with a single command
- Library update, fix order of app/hostname when using `prefixapp` and `prefix host`
- Update HA config to understand `prefixapp` and `prefixhost` settings
- Update HA to use a `state` message, e.g. `state/hostname/ha`, instead of top level MAC
- Minor tweaks to legacy URL handling

## 2024-05-14 Release

- New `no.icons` option to not show the icons on the web UI. So put back the ⏼ (power on/off icon) and tweaked others.
- Added kWh energy HA config template.
- HA `hvac_action` is now controlled by a setting `no.hvacaction` as only for Faikin auto mode, and causes confusion
- Slight tweak to `thermostat` mode to remove the `pushtemp`/`switchtemp` and make reference set point the hysteresis point.
- Changed settings around, `debug` is main one for S21 debugging
- Latest ESP IDF `5.2.1` (involved some BLE settings changes to compile, so please advise if any issues)
- `"state_class":"key` in HA config
- New library updates allowing re-ordering of MQTT topics.

## 2024-03-30/31 Release

- Started on Altherma_S handling - now sends polls and get replies, not processed yet.
- Minor tweaks to upgrade button.
- `heatover` and `coolover` now signed.
- Fix on how heat/cool adjusts are applied, I think. See set point explanation in [Advanced](https://github.com/revk/ESP32-Faikin/blob/main/Manuals/Advanced.md).
- Add a `tempnoflap` to limit time between target temp changes.
- Option to not apply adjust for reference and measured temp difference.
- Option to set target based on current temp as measured on aircon.
- Added a `Wh` meter report (S21), no HA config, etc, yet.
- Improved legacy URLs data.
- Release on 30th had incorrect default for `temp.track` and you should upgrade to later release if this impacts your usage.

## 2024-02-28 Release

- More work on CN_WIRED, we could do with a tester with an oscilloscope
- Tweak to CN_WIRED swing/LED
- Include copies of the 8266 back port binaries
- Handling (ignoring) extra decimal places on setting temp for daikin auto over HA

## 2024-02-15 Release

- GoveeLife GVH5105 BLE support
- Much simpler controls for which protocol to use (`nos21`, `nox50a`, `nocnwired`, `noswaptx`, `noswaprx`)
- More controls and options for CN_WIRED testing
- Fix settings password stuff

## 2024-02-11 Release

- More on demand control linking to HA
- Slight tweak to S21 auto/quiet mode logic (tricky as S21 does not report quiet)
- Slight tweak on legacy URLs for Domoticz Daikin plugin

## 2024-02-08 Release

I have had a lot of requests whilst away on holiday, so expect various beta releases over the next few days.

- Prettier (slider) on/off settings in the settings page and other layout tweaks.
- Allow `appass` to be set, without `apssid` to set a password on the AP mode when not on wifi.
- A load of settings to turn off features that your unit does not do, e.g `noswingw`, `nosensor`, etc.
- Web control settings with *Advanced* menu.
- I am still catching up with 4 days holiday, so bear with me.
- An `led` control settings now.
- More work on HA for demand control
- `coolback`/`coolover` may have been incorrectly applied.
- Password protections on settings (not sent securely, use carefully on local network you control).
- Separate controls for web controls and web settings now.
- Some slow progress on CN_WIRED

## 2024-02-01 Library update

My main underlying library has had a major rework for settings management. This should all be compatible. I have issued a beta release with this for people to test. Do let me know any issues.

Oddly enough my main issue is the blinking LED. If you have any issues, let me know.

## 2024-01-31 Minor tweaks

- Option to switch to beta s/w release.
- Demand control not enabled when seeing 99% (some units seem to report this).
- Option to disable demand control when it is detected.

## 2024-01 CN_WIRED

This is an interface on some models and there are several people helping me with this (as I don’t have one). Hopefully I’ll have working support for this soon.

## 2024-01 Demand control

The main change I am working on at the moment is *demand control*. This is, apparently, a feature in the Daikin app, and has been requested. As such, devices which handle this, using `S21` show a demand control slider on the web interface now. I am not an expert on what it does, but seems to be to reduce the load on the external unit (and hence noise).
