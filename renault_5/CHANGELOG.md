# Changelog

## Unreleased

- Updated the base image and bundled YAML library. No change to vehicle polling or controls.

## 1.10.2

- Dashboards no longer reference a personal theme. Bubble pop-ups keep their dark design and readable text even when Home Assistant uses a light theme. For an auto-deployed dashboard, enable `redeploy_dashboard` and restart the app; redeploying replaces dashboard edits. For a manually pasted dashboard, paste the updated dashboard YAML again, preserving any personal edits first.
- Updated the bundled XML library. No change to vehicle polling or controls.

## 1.10.1

- **Dependencies updated:** the Home Assistant base image, `renault-api` (0.6.3) and `paho-mqtt` (2.2.0). No change in behaviour.
- **Security scan fix:** the image now upgrades `krb5-libs` to 1.22.3 or later, which clears 16 high-severity findings reported against the base image. The add-on does not use Kerberos, so nothing was exposed in normal use.

## 1.10.0

- **Fixed: clearing Account ID auto-detects the account again.** Clearing `account_id` used to send
  the literal word `null` as the account id instead of auto-detecting the account.
- **Base image updated** to the current Home Assistant 3.24 build (Python 3.14.10, curl 8.23.0). No change in behaviour.
- **Start Air Conditioner can be set to a fixed target temperature.** Leave `precondition_temperature` empty to keep using the car's own preconditioning temperature (shown as Desired Temp on the dashboard, with a 21 °C fallback when the setting cannot be read), or enter 16–27 °C to override it.
- The latest poll reaches MQTT after a delayed broker connection or reconnect, without waiting for another poll.
- **Climate Start and Stop keep their order**, even when login is slow; other controls remain independent.
- **Temporary capability-check failures recover automatically** after healthy polls, restoring supported controls without a restart.
- **Failed polls retain the last good readings** in MQTT and the status panel, with original vehicle timestamps and updated diagnostics.
- **Expired API sessions trigger API Auth Failure immediately** and force a fresh login on the next poll.
- **Climate schedule polling waits until the endpoint is confirmed** instead of calling it after a failed startup check.
- **Startup and recovery fixes:** dashboard auto-deploy times out on a silent Home Assistant proxy instead of hanging before polling starts and removes an empty dashboard if saving its layout fails; a failed location fetch keeps the last usable GPS timestamp; and a failed poll saves state so a restart no longer re-probes everything the car just refused.
- **Standard dashboard clean-up:** the Last Charge section drops the duplicate Initial and Uplift tiles, the troubleshooting card names **API Auth Failure** consistently, and deployed section headings wrap long titles on Home Assistant 2026.10 too.
- **Last Successful Poll now uses a cloud-check icon** instead of the generic eye.

- **Test Charge now ships as a self-contained optional package.** Manually install
  `dashboards/Packages/r5_test.yaml` under `/config/packages/`, enable packages in
  `configuration.yaml`, check the configuration and restart Home Assistant to load its helpers,
  templates and automations. The app's dashboard auto-deploy does not install packages. See
  [Installation](dashboards/INSTALLATION.md#optional-extras) for the package and template setup.
- **Test-mode sensor IDs are now `sensor.r5_test_*`.** If you used an upstream test package,
  remove its R5 test definitions before loading the bundled replacement, then migrate references
  in your dashboards and automations from bare `sensor.test_*` to the matching `sensor.r5_test_*`
  names. Energy Stored is `sensor.r5_test_last_charge_energy_stored`. Remove obsolete bare
  test entities from the entity registry after replacing their definitions; do not remove helpers
  still used by another dashboard. Reload/restart after your YAML changes. Re-copy the dashboard
  or set `redeploy_dashboard: true` for one app restart, then restore `false` (redeploy overwrites
  layout edits). Production sensors and controls keep their existing IDs.
- **New installs deploy the standard dashboard by default.** Existing `deploy_dashboard: none`
  selections remain `none`. Choose `none` before first start if you manage dashboards manually.
- **Dashboard setup and usage now have separate guides**, including R5 trim/colour renders,
  colour-matched map markers, and manual installation of the bundled pretty-location template.

## 1.9.2

- **Security: the image moves to Alpine 3.24.3**, with security fixes in musl (1.2.6-r3,
  CVE-2026-107891), OpenSSL (3.5.9) and zlib (1.3.2-r1, CVE-2026-85091). No change in behaviour.

## 1.9.1

- **Dashboard images load again.** 1.9.0 was published without its `v1.9.0` git tag, and the
  add-on writes that tag into a dashboard's image links when it deploys it, so a dashboard the
  add-on deployed or redeployed while running 1.9.0 shows none of its images (background, car,
  charge indicator). If that is yours, update to 1.9.1 and redeploy once more
  (`redeploy_dashboard: true`, restart, then set it back to `false`); this replaces your edits to
  that dashboard. To keep them instead, open the dashboard's raw configuration editor and replace
  `@v1.9.0/` with `@v1.9.1/`. A dashboard deployed on an earlier version, or pasted by hand, is not
  affected. Nothing else changes from 1.9.0.

## 1.9.0

- **renault-api 0.6.1.** No change in what the R5 exposes. Renault now requires two-factor
  sign-in for some accounts; the add-on cannot complete it, and such an account shows as API Auth
  Failure.
- **Tile names are readable again on Home Assistant's light theme.** The standard dashboard keeps
  its dark sections whatever the theme, but on the light theme the cards inside drew dark text on
  them, so names such as Battery Level were nearly invisible. The sections now set light text.
- **Car commands are no longer replayed after a restart.** A command left retained on the broker
  (for example by an automation publishing with retain) used to run again every time the add-on
  restarted or reconnected; it is now ignored with a warning, and an empty payload never fires a
  command.
- **The add-on now waits for the MQTT broker** if the broker is not up when it starts, retrying with
  a backoff and logging each attempt, instead of exiting. Values then appear from the first poll
  after the broker comes up. A wrong broker host or port therefore no longer stops the add-on:
  look for `MQTT broker … unreachable — retrying` in the log.
- **Logs are safer**: error tracebacks are redacted like other log lines, and the optional debug
  dump masks more spellings of location and number-plate keys, and the car's nickname.
- **Charge limits outside the sliders' range are no longer sent to the car.** A value published
  to `renault_5/cmd/soc_min_target` or `soc_max_target` by an automation or another MQTT client is
  refused with a warning when it is outside the slider's range (15–45%, 55–100%, in steps of 5), not
  a whole number, or would leave the minimum at or above the target. The sliders are unchanged.
- **The Last Charge section now shows without the optional test package.** The standard dashboard
  only showed it when the package's test-panel helper existed and read "off", so a default install
  never saw it. The Run Test Charge button on the Bubble Card dashboard is likewise hidden until the
  package is installed. With the package, nothing changes.
- **Section headings on the standard dashboard wrap again on Home Assistant 2026.10**, which draws
  their titles differently and was cutting long ones short on narrow phones.
- **To get the dashboard fixes above, update your dashboard**: an existing one is never
  overwritten on its own. If the add-on deployed it, set `redeploy_dashboard: true` and restart
  (this replaces your edits), then set it back to `false`. If you pasted it yourself, paste
  `front-end.txt` / `front-end-bubble.txt` again.
- **Security: updated aiohttp and multidict** (and yarl alongside them) to versions that clear
  published security advisories in the previous ones.
- **The image no longer ships the base image's unused `tempio` binary.** It used to be rebuilt from
  source to clear scanner findings; nothing uses it, so it is now removed. No change in behaviour.

## 1.8.15

- **Updated to renault-api 0.5.14.** The library's endpoint table for the R5 (`R5E1VE`) is
  unchanged; the corrections in this release are for the A290. One change reaches every model: an
  `err.func.wired.unauthorized` reply now raises `UnauthorizedException` instead of the generic
  response error. No settings change and no entity change.
- **Updated PyJWT to 2.15.1** (from 2.13.0), clearing thirteen advisories that fail `pip-audit`.
  PyJWT is a transitive dependency, used only by renault-api to read the expiry of the sign-in
  token it has just received from Renault, without checking its signature; the add-on never
  verifies tokens or uses HMAC keys, so this is hygiene rather than a fix for an exploitable
  path here.
- **API Auth Failure now turns on when Renault's API answers "unauthorized" to the battery
  request.** That reply (`err.func.wired.unauthorized`) reads
  `('err.func.wired.unauthorized', 'Not authorized')`, which contains none of the words the add-on
  looked for, so it counted as an ordinary failure: the sensor stayed off, and the sign-in was only
  dropped on every third failed poll. It is now recognised by what it is, so the sensor turns on
  and the sign-in is dropped at once, so the next poll signs in again. Poll Failing is unchanged.
  This covers the battery request only, because that is the one request whose failure fails the
  whole poll: the same reply on any other, optional request (mileage, climate, preconditioning
  settings and schedules, charge limits, tyres, charge mode, location, charge history) is logged
  and the poll carries on, exactly as before. This gap is not new and was not caused by the
  renault-api 0.5.14 update (0.5.13 produced the same text); 0.5.14 only gives the reply a class
  of its own, which is what makes recognising it by type possible. Renault's reply can also mean
  a permissions problem and not an expired sign-in; then the sensor is on for a cause signing in
  again will not cure, and the add-on signs in again on each poll while it lasts (about every 30
  minutes once its retry delay has backed off). No settings change and no entity change.

## 1.8.14

Matches the a290 twin's policy.

- **MQTT keepalive is now 60s, not 30s.** Halves the keepalive pings the poller sends its
  broker; no behaviour change users would notice, other than slightly less MQTT chatter.
- **A failed poll only forces a fresh Renault login on a confirmed auth error, or every 3rd
  failure otherwise.** Every failure used to re-authenticate, including a transient network
  blip that had nothing to do with the login — needlessly discarding a still-good session and
  risking Renault-side throttling from repeated logins during an outage.

## 1.8.13

Matches the a290 twin's 1.28.8.

- **Bubble dashboard: a section heading that wraps keeps its yellow rule.** Since 1.8.9 a long
  heading wraps onto a second line instead of being cut off, but on narrow phones the wrapped
  heading pushed the yellow line beside it down to nothing. The line now keeps a minimum width, so
  "Batt / Range / Mileage", "Update / Test / Errors" and "Charging Schedule" show it again at 360px.
  Re-copy or redeploy the Bubble dashboard to pick it up (`redeploy_dashboard: true`, or paste
  `front-end-bubble.txt` again).

## 1.8.12

Matches the a290 twin's 1.28.9.

- **Pop-up button names no longer scroll and clip; they wrap instead.** The Presets "Steering
  Wheel" toggle, the main menu's "Smart Charging" button, and the Diagnostics and Last Charge
  buttons used to show a scrolling marquee that could cut a name short with a fade on narrow
  phones. They now wrap onto a second line, matching the rule already applied to separator
  headings and tile labels.
- **Last Charge and Diagnostics buttons are two per row, not three.** A row of three left too
  little room for a name beside its icon on a phone. Last Charge's nine captured-data buttons
  are now five rows of two (the last on its own); Diagnostics' three buttons are two rows.
- **Activity's timestamps, and Last Charge's Started, Ended and Date, show a short date**
  ("27 Sep 09:30") instead of Home Assistant's full date and time, which no longer fit once the
  scrolling stopped.
- **The UI gate that renders these dashboards now catches two kinds of clipping it missed
  before:** a name cut short behind a fade (the scrolling marquee), and a name or date cut off
  vertically by a two-line limit. Nothing in the add-on itself changes; this only affects how
  its bundled dashboards are tested.

## 1.8.10

Matches the a290 twin's 1.28.7. Shared core `renault-mqtt` v0.19.0.

- **An entity the add-on retires no longer stays behind as a permanent orphan when Home Assistant
  was offline at the time.** The add-on retires an entity (the old `soc_min_target` and
  `soc_max_target` sensors, now sliders, an endpoint the car turns out not to support, or the
  location tracker when `publish_location` is switched off) by clearing its retained discovery
  config. If Home Assistant was not running at that moment it never saw the clearance, and the
  entity sat in the registry as _unavailable_ for good. The add-on now re-publishes its discovery
  whenever Home Assistant announces it is online, and sends each retirement in a form Home
  Assistant acts on even for an entity it has never seen in the current run, so such orphans clear
  on the next Home Assistant start. One path, the location opt-out, is covered by the core's unit
  tests but not by its end-to-end Home Assistant harness; the other paths are.

## 1.8.9

Matches the a290 twin's 1.28.6.

- **Bubble dashboard: section headings inside pop-ups no longer get cut off.** On phone widths
  the "Batt / Range / Mileage", "Update / Test / Errors" and "Charging Schedule" headings ran out
  of room inside their pop-up and were clipped mid-word. All thirteen headings, and the Smart
  Charging one the add-on adds when a charger is configured, can now wrap onto a second line
  instead. Re-copy or redeploy the Bubble dashboard to pick it up (`redeploy_dashboard: true`, or
  paste `front-end-bubble.txt` again).

## 1.8.8

Matches the a290 twin's 1.28.5. Shared core `renault-mqtt` v0.18.0.

- **Entity ids are now pinned by the add-on to the names Home Assistant already assigns.** Every
  entity's discovery config now carries `default_entity_id`, set to the id Home Assistant derives
  from the device and entity names (`sensor.r5_battery_level` and so on), so a future rename of
  the car's device, or an area assigned to it, cannot put a prefix on the ids the bundled
  dashboards use. Entities already registered keep the ids they have: on a plain install those are
  the same ids, so nothing changes. If yours already carry a prefix (for example
  `sensor.garage_r5_battery_level`, from a device put in an area before its entities were first
  registered), the pin does not rename them; see _Entity ids with an area prefix_ under Entities in
  the docs.

## 1.8.7

Matches the a290 twin's 1.28.3, ported after 1.8.6 had already mirrored its 1.28.4.

- **The add-on's AppArmor profile now names the policy version it was written for.** Without that,
  a newer AppArmor compiles the profile using the running kernel's newest rules. Under enforcing
  AppArmor on Linux 6.17 with AppArmor 4.1, the a290 twin, whose profile is the same, was denied
  the internal socket its process supervisor needs and never started. Home Assistant OS currently
  ships an older AppArmor, so no install is known to be affected today; the pin keeps the profile
  meaning what it was written to mean when that changes. Nothing else changes: no options,
  entities or dashboards move.

## 1.8.6

Matches the a290 twin's 1.28.4.

- **Standard dashboard: the Location and Last Updated / Last Seen tiles match the tiles around
  them again.** Mushroom 5 rebuilt its template card from different parts, so the styling these
  two tiles carried no longer found anything to apply to. They showed a small icon with no
  coloured circle, larger text in a different font that did not wrap, and a dark sub-line instead
  of the yellow one. They now get the same 55px icon circle, small wrapping text and yellow
  sub-line as the cards beside them. Re-copy or redeploy the standard dashboard to pick it up
  (`redeploy_dashboard: true`, or paste `front-end.txt` again).
- **Smart Charging: the off-peak tile gets the same fix, and its rate shows in colour again.**
  With `charger_dispatching` set, the tile now matches the Smart Charging cards beside it on the
  standard dashboard, and on both dashboards its label is green for **Off-peak** and red for
  **Peak rate** as intended; it had been showing in the plain text colour. On narrow phones the
  Bubble pop-up could cut "Now: Peak rate" short; it now wraps onto a second line. The add-on
  adds this tile itself when it deploys a dashboard, so redeploy (`redeploy_dashboard: true`) to
  pick it up.
- **Bubble dashboard: the Location tile in the Status and Location pop-ups gets the same fix.**
  It had the same small icon and unstyled, non-wrapping text, and now shows the 55px icon circle,
  small wrapping text and yellow address line it was designed with. Re-copy or redeploy the Bubble
  dashboard to pick it up (`redeploy_dashboard: true`, or paste `front-end-bubble.txt` again).

## 1.8.5

Matches the a290 twin's 1.28.2.

- **Pressing the same button again while it is still being sent sends it to the car once.** The
  add-on already ignored a repeat within 5 seconds, but a login to Renault can take up to a minute,
  so a second press after 5 seconds while the first was still logging in reached the car too (two
  horn blasts, two climate starts). A repeat is now ignored, and logged, for as long as the first
  press is still being sent, as well as for 5 seconds from it. Each button is separate, so Start
  Climate followed straight away by Stop Climate still sends both, and the charge-limit sliders
  still apply every value.
- **A press that failed before anything reached the car no longer blocks the retry.** If the login
  to Renault failed, pressing again straight away used to be ignored as a repeat although nothing
  had been sent. It now goes through. Once the car has been sent the action, a repeat within 5
  seconds is still ignored, because the first may have worked.
- **The 5-second window is timed on a clock that the system time cannot move.** If the system clock
  was corrected backwards just after a press (by NTP or by hand), that button could stay ignored
  for as long as the correction.

## 1.8.4

Matches the a290 twin's 1.28.1.

- **The standard dashboard says "Last Seen" instead of "Car Parked".** When the car has not
  reported for longer than `stale_hours`, the Last Updated tile now reads **Last Seen** with the
  time underneath, under a clock icon instead of the parking lights. "Car Parked" was a guess: an
  old report looks the same whether the car is asleep on the drive or its own connection to
  Renault has failed, and the add-on cannot tell which. Nothing else changes: `data_stale`,
  `poll_failing` and the Not Polling card behave as before.
- **Bubble dashboard: the Home, Car and Test buttons in the bottom bar no longer sit on top of
  each other.** Bubble Card sizes those buttons by measuring them. On a first load it measured them
  while the bar was still hidden, got zero, and stacked all three in one spot until any entity
  changed state. The bar is now laid out with plain CSS, so it no longer depends on that
  measurement.
- **To pick both up, redeploy or re-copy the dashboards:** set `redeploy_dashboard: true`, or paste
  `front-end.txt` / `front-end-bubble.txt` again. An existing dashboard is not changed by the update
  alone.

## 1.8.3

- **Now requires Home Assistant 2026.8.1 or newer** (was 2026.7.1). If your Home Assistant is
  still on 2026.7, update it first: the Supervisor will not offer this version until you do.
  The app is tested at 2026.8.1 and at the current stable release.

## 1.8.2

- **Requires Home Assistant 2026.7.1 or newer**, now declared in the app's manifest. The
  Supervisor will not install or update the app on an older Home Assistant; if yours is older,
  update Home Assistant first. Nothing else changes. The app is now tested at both ends of that
  range, the declared minimum and the current stable release.

## 1.8.1

- **Fixed: a failing add-on no longer polls Renault faster than a healthy one.** After a failed
  poll the add-on waits longer each time, up to 30 minutes. With a `poll_interval` above 1800 that
  cap was _shorter_ than the interval, so at 3600 a failing add-on retried every 30 minutes while
  a working one waited an hour. The cap is now 30 minutes or your interval, whichever is longer.
- **Fixed: a slow Renault server can hold up a request for at most 60 seconds, down from 5
  minutes.** Each call to Renault is now limited to 60 seconds, and 10 to connect. Before this, a
  button press, a charge-limit change or the startup check could each wait up to 5 minutes on
  every call that hung, and a login makes several calls. Matches the A290 twin.

## 1.8.0

- **The standard dashboard now says "Car Parked" instead of raising an alarm.** The Last Updated
  tile leads with _when the car last reported_: a parking-lights icon and **Car Parked** when it
  has been asleep longer than `stale_hours`, or **Last Updated** with a green connected icon when
  it is reporting. The time is the second line either way, because that is the useful fact.
- **The red pulsing "Stale Data" card now means "Not Polling".** It was triggered by
  `binary_sensor.r5_data_stale`, which since 1.6.0 measures how old the _car's_ reading is — so it
  pulsed red every night for a car that was simply parked. It now triggers on
  `binary_sensor.r5_poll_failing`: the add-on cannot reach Renault, which is the case actually
  worth alarming about. Its pop-up spells out the difference.
- Corrects two pop-ups that still described the old meaning: the Last Updated one said the
  timestamp was "the last successful poll" (it is the car's report time; **Last Successful Poll**
  is the add-on's), and the alarm one said `stale_hours` defaults to 6 (it has been 36 since
  1.6.0). The `stale_hours` row in the Documentation tab said the same, and is corrected too.
- **The Last Charge Type icon is coloured again, on both dashboards.** It matched labels the
  add-on never publishes (`Rapid DC`, `Fast AC` and so on), so it stayed uncoloured whatever the
  charge. It now matches the two values the sensor reports: **Home** green, **Rapid/Public**
  orange. Matches the A290 twin's 1.27.1.
- **To pick this up, redeploy the dashboard.** Deployment is create-once, so an existing dashboard
  is not rewritten on upgrade. Set `redeploy_dashboard: true` for one restart (that overwrites any
  edits you made to the deployed dashboard), or, if you pasted it in by hand, re-copy
  `front-end.txt` (and `front-end-bubble.txt` for the colour fix).

## 1.7.0

- **The Refresh Location button is now off by default. If you use it, upgrading removes it.**
  `button.r5_refresh_location` disappears from Home Assistant, and pressing it any other way — an
  automation, a voice assistant, a script — is ignored and logged instead of reaching the car.
- **To get it back**, set `enable_refresh_location: true` on the Configuration page and restart. It
  also needs `publish_location: true`. Read the option's description in the Documentation tab
  first: it spells out the trade-off.
- **Why.** On a parked car the button can be destructive. The car is asleep and usually cannot get
  a GPS fix, and its "no position" answer then **replaces the last known position that Renault
  holds**, on a current timestamp, so it looks like fresh data. Only completing a journey restores
  it — which, for a car driven occasionally rather than daily, can mean weeks. Your car is not
  affected; only its recorded position is.
- **What this rests on.** It was established by a controlled test on an **Alpine A290**, which
  shares the R5's CMF-BEV platform: a valid fix survived days of parking, the press replaced it,
  the next journey restored it. It is reported upstream as
  [hacf-fr/renault-api#2250](https://github.com/hacf-fr/renault-api/issues/2250) (section 3). **It
  has not been separately confirmed on a Renault 5.** The default is off here too because the two
  cars run the same platform and share the same core, and the harm is silent.
- **Why you may not have noticed.** Since 1.5.0 the add-on rejects the bad coordinates, so Home
  Assistant keeps showing your last good position and looks healthy — while Renault's own app can
  show no position at all. That protects the dashboard, not the car's record, which is why the
  button is withheld rather than its output filtered.
- **Bundled dashboards.** Both carry a Refresh Location tile. A dashboard deployed with
  `deploy_dashboard` now leaves that tile out unless the option is on. **A dashboard you already
  deployed keeps it** — deployment is create-once, so it is not rewritten on upgrade — and tapping
  it then presses a button that no longer exists. Either delete the tile, or set
  `redeploy_dashboard: true` for one restart (that overwrites any edits you made to the deployed
  dashboard). If you pasted a bundled dashboard in by hand, delete the tile yourself.
- Picks up shared core `renault-mqtt` v0.17.0.

## 1.6.1

- **Fixed: `log_level: debug` no longer writes raw Renault API responses to the Log.** At debug
  the `renault-api` library logs every Kamereon request URL and body and the full response,
  unredacted: unrounded GPS coordinates and account data included. The add-on now never lets the
  library's own loggers go below `info`, so `debug` shows the add-on's own diagnostics only. To inspect API responses, use `debug_dump: true`, which goes through
  the redactor. Matches the A290 twin.

## 1.6.0

- **Fixed: a car that stops reporting no longer reads as healthy.** `Data Stale` was wired to
  whether the _poll_ succeeded and forced off on every successful poll — so it answered "can we
  reach Renault?" and never "is this reading current?". On the A290 twin the car last reported on
  4 September, the add-on polled successfully every five minutes for the next 68 hours, and
  published the same three-day-old payload as fresh: 55% battery against an actual 83%. This
  repo carried the identical code. `Data Stale` now measures the age of the timestamp _inside_
  the car's own reading.
- **New: `binary_sensor.r5_poll_failing`** takes over the old meaning — the add-on cannot reach
  Renault — using exactly the rule `Data Stale` used to apply, so no alerting is lost. **If you
  have an automation on `Data Stale` built to catch connectivity problems, point it at
  `Poll Failing`.** A parked car reads `Data Stale: on` + `Poll Failing: off`, which together mean
  "everything is working, the car simply has not reported since its last journey".
- **New: `sensor.r5_last_successful_poll`** — when the add-on last got through, next to
  `Battery Last Activity`, which is when the _car_ last reported.
- **Fixed: the climate schedule sensors now go `unavailable` instead of blank.** `hvac-settings`
  fails permanently on some vehicles, so the circuit breaker stops calling it — and the two
  sensors it feeds were rendering as empty strings, indistinguishable from "the car reported
  nothing". Their availability now follows whether the add-on actually published a value.
- **`stale_hours` now defaults to 36 hours, up from 6.** Six was the right threshold when this
  measured poll health; for "how old is the car's reading" it is shorter than a normal overnight
  park. **Existing installations keep their configured value.**
- **Fixed: `Battery Last Activity` no longer invents a timestamp.** A payload carrying no
  timestamp was stamped with the current time, which made staleness permanently unfireable.
- Picks up shared core `renault-mqtt` v0.16.0.

## 1.5.1

- **Documents when the values actually update — and why a parked car looks "stuck".** The car
  does not report continuously: it commits a batch of data when it is **powered off** and then
  sleeps, so polling a sleeping car returns the same trip-end values indefinitely. Measured on
  the A290 twin (same CMF-BEV / KCM platform) parked after a drive ending 12:03 UTC —
  battery-status 12:03:20, location 12:02:41, climate 11:46 — all three still unchanged eight
  hours later. **Mileage** and **Location** only move after a completed journey; battery, range
  and plug values refresh only while the car is awake (briefly after power-on, and during a
  charge).
- **Clarifies that `Data Stale` on a parked car is expected, not a fault.** It measures how old
  the _car's_ reading is, so an overnight park will turn it on — the readings really are older
  than `stale_hours`.

Documentation only — no behaviour change.

## 1.5.0

Mirrors the Alpine A290 add-on's v1.22.0–v1.23.1 fixes (the two projects are kept in lockstep).

- **Fixed: the car could report `not_home` while parked at home.** When the Renault API has no
  position it does not return an error or a null — it returns an out-of-band _sentinel_:
  latitude `91`, longitude `181`, each exactly one unit past the maximum, carried on a
  genuinely fresh timestamp. The add-on published that as a real coordinate, so the car flipped
  to `not_home`, and because the timestamp looked current the GPS-stale guard switched _off_ at
  the same moment — a fresh non-answer is worse than a stale answer, because nothing is left to
  catch it. Coordinates are now validated (range, `0,0` null island, NaN) and a payload with no
  usable fix is rejected, so the last known-good position stays put; the GPS-activity timestamp
  is deliberately _not_ advanced either, so the stale guard stays armed. This was diagnosed on
  the A290, but the sentinel is Renault-side behaviour rather than a per-model quirk, so the R5
  was exposed to the same payload.
- **Fixed: a warning every five minutes if `hvac-settings` stops answering.** The endpoint is
  now protected by a circuit breaker: after three consecutive failures the add-on stops calling
  it and says so once, retries roughly hourly, and re-enables itself automatically on recovery.
  A car whose endpoint works is completely unaffected — the breaker reads what the endpoint
  actually does rather than what the platform advertises, which on the A290 proved to be the
  only reliable signal. The two climate-schedule sensors are unchanged on a healthy car.
- Picks up shared core `renault-mqtt` v0.15.0, which also extends `debug_dump` to cover the
  location endpoint.

## 1.4.2

- **Clearer logs when an entity is missing.** The add-on withholds entities for several different
  reasons — the car does not expose the endpoint, the object_id was retired in a previous version,
  or there was simply nothing to publish — and previously reported all of them the same way. The
  log now names what was withheld and why, so "why is this entity missing?" is answerable from the
  log alone. In particular, if your vehicle does not expose Renault's SOC endpoint, the log now
  says so explicitly rather than silently omitting the Min/Max SOC controls.
- Picks up shared core `renault-mqtt` v0.13.1. No behaviour change beyond the logging.

## 1.4.1

- **Fixed: Min SOC and Target SOC were blank on the charging card.** The two values are set from
  the dashboard, so they were changed from read-only sensors into `number` entities — but the
  bundled dashboards were never updated and kept reading the old `sensor.r5_soc_min_target` /
  `sensor.r5_soc_max_target`. Those entities no longer exist, so the card fell back to showing a
  dash. Both dashboards now read `number.r5_soc_min_target` / `number.r5_soc_max_target`.
  Reported in [#50](https://github.com/MatthewHobbs/r5-ha-addon/issues/50).
- **Upgrading is automatic** — replace your dashboard from the updated `front-end.txt` or
  `front-end-bubble.txt` to pick up the fix. If the values are still blank afterwards, your
  vehicle may not expose Renault's SOC endpoint at all; the add-on log now says so explicitly.
- **Internal:** added a conformance test that fails if a bundled dashboard or the UI test harness
  references an entity this build does not publish, so this class of drift cannot ship again. It
  immediately found three stale entities in the test harness, now removed.

## 1.4.0

- **Fixed: the car's location entity never showed Home or a zone.** `device_tracker.*_location`
  was stuck reading `online` regardless of where the car actually was. The add-on published
  connectivity to the tracker's state topic on every poll, and Home Assistant turns a state payload
  into the entity's location name, which then takes priority over the GPS coordinates — so the
  coordinates were being collected and then ignored. The tracker now publishes coordinates only,
  and Home Assistant resolves Home / a zone name / away from them as it should. Connectivity is
  unchanged and still shown via the entity's availability.
- **Upgrading is automatic.** The old retained value is cleared for you on first start; the entity
  should show its real location within a poll or two. No action needed.

## 1.3.5

- **Smart Charging: "Bump Charge" is now labelled "Charge Now."** The dashboard's bump/boost
  control (from the `charger_bump_charge` option) now reads **Charge Now** — the plain-language
  name for the remote "charge now while away" control. Same entity and behaviour; label only.
  Re-import the dashboard (or `redeploy_dashboard: true`) to pick it up. (Mirrored from the A290.)

## 1.3.4

- **Account auto-discovery hardened (parity with the A290).** Discovery now selects the account
  whose garage actually contains your configured VIN rather than assuming the first `MYRENAULT`
  account, falling back to the previous behaviour if none matches. No behaviour change for R5
  owners (the R5 is under a MYRENAULT account); this keeps the code in lockstep with the A290,
  whose car is registered under a MYALPINE account.

## 1.3.3

- **Security: bump `aiohttp` to 3.14.3.** Clears three advisories affecting the
  transitively-pinned `aiohttp` 3.14.1 (`PYSEC-2026-3545`, `-3546`, `-3547`; fixed upstream in
  3.14.2/3.14.3). Lockfile-only refresh (`requirements.txt`) — no behaviour, entity, or
  `object_id` change. (Mirrored from the A290.)

## 1.3.2

- **Available Energy now populated ([#30](https://github.com/MatthewHobbs/r5-ha-addon/issues/30)).**
  The R5's battery data doesn't include `batteryAvailableEnergy`, so the _Available Energy_ sensor
  was always unknown. It now falls back to an estimate from the battery SoC × your configured
  `battery_capacity_kwh`. (Shared fix via the renault-mqtt package; mirrored in the A290.)

## 1.3.1

- **Internal: the shared package was renamed `renault-ha-core` → `renault-mqtt`** (named for what
  it does — publish Renault telemetry to MQTT for Home Assistant). This add-on now installs it
  from the renamed repository/package. No user-facing behaviour change — every entity, `object_id`,
  MQTT topic, and command topic is identical to 1.3.0 (verified by a byte-for-byte discovery diff).

## 1.3.0

- **Internal: adopt the shared `renault-mqtt` package.** The code this add-on runs in
  common with its Alpine A290 sibling (config/redaction, MQTT discovery, charge-session
  reconciliation, the API debug dump, and the pure parse/format helpers) now lives in one
  installed package instead of being hand-mirrored between the two repos. No user-facing
  behaviour change — every entity, `object_id`, MQTT topic, and command topic is identical
  to 1.2.0; this is purely a maintainability move so fixes land once for both add-ons.

## 1.2.0

- **Location is now fully opt-out — new `publish_location` option (default on).** Set
  `publish_location: false` and the add-on fetches no GPS, publishes no `device_tracker`, and
  **clears any previously-retained location** off the MQTT broker (the retained tracker config
  and the two `renault_5/location/*` topics are wiped), and the **Refresh Location** button is
  removed (its command is ignored too). Privacy-minded users can now run with **zero location
  footprint** on the broker. `gps_precision` still coarsens the fix when location is on.
- **Error messages are redacted before they're logged or served.** Renault/Kamereon request URLs
  embed the VIN and account id, so an ordinary transient API/HTTP error string could previously
  carry them into the container log and the status panel's `/api/state`. Those error strings are
  now scrubbed (VIN / account id / credentials masked) on every log and panel path — via an
  explicit `redact()` at the error paths plus a central `_RedactingFilter` on the root log
  handler. Auth failures are also detected by HTTP status (401/403), not only message text.
- **Reproducible, integrity-checked dependency builds.** The image now installs from a
  fully-resolved, hash-pinned lockfile (`requirements.txt`, generated from `requirements.in`)
  with `pip --require-hashes`, and the HA base image is pinned by digest as well as tag.
- **Docs:** a "Personal data this add-on processes" section, the status-panel trust boundary,
  and an MQTT command-topic ACL note. Removed the false "Cosign-signed" wording (the image
  carries a real, verifiable build-provenance attestation instead — see the release notes).
- Mirrors **A290 v1.17.0**; also picks up the release-pipeline hardening (real provenance +
  the phantom-version publish-on-PR gate) already shipped separately.

## 1.1.1

- **Bundled `tempio` rebuilt to clear inherited CVEs.** The stock `/usr/bin/tempio` in the HA
  base image was compiled against an old `golang.org/x/crypto` on a stale Go toolchain, so
  vulnerability scanners flagged it for a batch of CVEs (all in the unused `crypto/ssh` path,
  plus Go stdlib — never reached at runtime). The add-on now rebuilds `tempio` from a pinned
  upstream commit on a current Go toolchain with `x/crypto >= 0.52.0` and overwrites the base
  copy. Verified: trivy reports 0 CVEs on the result. No behaviour change — purely supply-chain
  hygiene of the shipped image. (Mirrors A290 v1.16.3.)

## 1.1.0

Catch-up release bringing the R5 add-on in line with the Alpine A290 (v1.15.1 → v1.16.2 + infra),
now that the shared runtime is verified on hardware.

- **Base image moved off end-of-life Alpine 3.19 to current Alpine 3.24** (`ghcr.io/home-assistant/base:3.24`,
  multi-arch). Alpine 3.19 stopped receiving security updates in Nov 2025; 3.24 is supported until
  June 2028. Python runtime moves **3.11 → 3.14**; the pinned deps are unchanged and install/run
  cleanly on 3.14. The base is now pinned in the Dockerfile (no more `build.yaml`).
- **Privacy: `debug_dump` redaction now covers more personal fields** — vehicle delivery/registration
  dates, privacy-mode setting, `vehicleId`/`batteryCode`, stolen-vehicle-tracking flags, the build-spec
  `assets` block, plus defense-in-depth token/credential field names. Docs updated to match.
- **Off-peak badge** shows "Schedule unavailable" instead of a blank sub-line when the charger
  exposes no off-peak window times.
- **Internal:** dashboard render-test harness hardened (transient-truncation stability filter +
  isolated pop-up capture; HA startup toasts stripped from docs screenshots), and the CI screenshot
  auto-refresh moved to a trusted `workflow_run` so its PAT never runs PR code.

## 1.0.0

**Feature parity with the Alpine A290 add-on** — the R5 add-on graduates to 1.0.

- **Smart Charging is now first-class on both dashboards** (mirroring the A290). When you set
  the `charger_*` options:
  - **Bubble dashboard** — a **"Smart Charging" tab** in the main menu: smart/bump-charge as
    compact toggles, a charge-target **slider** with the live **%** and an **80%** recommended
    marker, a target-time **dropdown**, and an **off-peak badge** showing the current rate
    (green "Now: Off-peak" / red "Now: Peak rate") plus the cheap-window times in 24-hour. The
    **Location** button moves to a full-width row.
  - **Standard dashboard** — a styled **"SMART CHARGING" heading + Mushroom cards** matching
    the Climate/Charging Presets (no more clashing white inputs), with the off-peak badge.
  - New optional **`charger_dispatching`** option for the off-peak badge (an off-peak tariff
    `binary_sensor` is the best fit).
- Both dashboards are verified by the UI-test render gate; nothing changes unless the
  `charger_*` options are set.

## 0.16.0

- **New: climate (preconditioning) schedule sensors.** Two new sensors surface the car's
  programmed climate schedule — **Climate Schedule Mode** and **Climate Ready Time** (the days
  and times the cabin is set to be preconditioned, e.g. `Mon 07:00, Fri 08:30`). Together with
  the charge-schedule sensors this gives the full "ready to go by" picture. Read-only, shows
  _unavailable_ when no schedule is set; nothing to configure.

## 0.15.0

- **New: scheduled-charging sensors.** Three new sensors surface the car's programmed charge
  schedule — **Charge Schedule Mode** (e.g. Scheduled vs Always), **Scheduled Charge Start**
  and **Scheduled Charge Duration** — read from the same settings the app already polls for
  preconditioning, so no extra API calls and nothing new to configure. They show _unavailable_
  on a car that doesn't expose a schedule.

## 0.14.0

- **Accurate Last Charge from Renault's own records.** When the car exposes its recent-charges
  history, the **Last Charge** sensors now use Renault's **authoritative per-session record**
  (start/end, SoC and energy recovered, duration, average power) instead of figures inferred
  from live battery polls. The live estimate stays as a fallback for a just-finished session
  the history hasn't posted yet — newest session wins, so the tiles populate immediately and
  settle on the official numbers once available. Automatic; no configuration needed.

## 0.13.0

- **Privacy: the car's GPS is rounded before publishing** to the retained MQTT topic —
  configurable `gps_precision` (default **4 dp ≈ 11 m**) instead of full precision; raise it
  for a more precise map pin, lower it for more privacy.
- **Internal (architecture): entity tables extracted into `catalog.py`** (out of `main.py`),
  matching the Alpine A290 add-on's structure — reduces lockstep drift. No behaviour change.
- **Internal: a contract test pins the renault-api fields the poller reads**, so a future
  library bump that renames a model field fails CI instead of silently breaking a sensor.
  (The R5 already auto-reconnected to MQTT; the A290 gained that in 1.8.0.)

## 0.12.0

- **New: optional "Smart Charging" card on the bundled dashboard.** If you control charging
  through a smart-charging integration (e.g. **Octopus Intelligent**, Ohme, Zappi, Wallbox),
  set the new `charger_smart_charge` / `charger_bump_charge` / `charger_target_soc` /
  `charger_target_time` options to your charger's entity ids and the deployed dashboard gains a
  **Smart Charging** card showing those controls next to the car's data. It's a built-in
  `entities` card (no extra HACS card needed), each blank option is skipped, and leaving them
  all blank (the default) adds nothing. Only affects the add-on's own bundled dashboards, not
  Topolino65's. See DOCS for the Octopus example.

## 0.11.1

- **More reliable dashboard auto-deploy.** The dashboard YAML is now **bundled in the add-on
  image and read locally**, instead of being fetched from `raw.githubusercontent.com` at
  deploy time — so `deploy_dashboard` no longer depends on GitHub being reachable when the
  add-on starts. (Images are still served from the jsDelivr CDN, unchanged.) This also brings
  the add-on's layout in line with the Alpine A290 add-on: the dashboards now live under
  `renault_5/dashboards/`. No change to entities, options, or the dashboards themselves.

## 0.11.0

UX pass — a fresh product + design review of the current dashboards, mirrored from the
Alpine A290 add-on (1.6.0) in lockstep.

- **`deploy_dashboard` stays off by default** (unlike the A290 add-on, which now defaults to
  `standard`). This add-on is a data layer for Topolino65's `renault-5-dashboard-view`, so it
  doesn't presume to auto-deploy its own bundled dashboard — set `deploy_dashboard` to
  `standard`/`bubble`/`both` if you want one. DOCS now make the Topolino65-vs-bundled choice
  explicit and explain where to find your VIN.
- **Last Charge tiles are now self-describing** (`Started / Ended / Duration`,
  `SoC Start / SoC End / SoC Gain`, `Energy Start / Energy End / Energy Added`) instead of
  repeating "Start/End/Gain" across all three rows.
- **Charge-limit (SoC) numbers stand out** — the value is now larger than its label, with the
  current SoC in white and the target in green.
- **Bubble dashboard: restored the "Stop Charging" signal** — the Commands pop-up now shows a
  disabled charge-control tile (parity with the standard dashboard) so the platform's
  charge-stop limitation is visible there too.
- **Fixes:** removed a duplicate "Initial" charging-power tile (same value as "Avg."); the
  "Run Test Charge" tile pointed at a non-existent entity (always "unavailable") — now wired
  to the real button.
- **`Drive Side` is hidden by default** (a RHD/LHD mapping artifact, not user-meaningful).
- **Status panel shows units** (range, kW, kWh, °C, distance per your locale).
- **Much lighter dashboards.** Backgrounds and the per-trim car renders converted to WebP and
  unused images removed — the bundled image assets dropped from ~8 MB to ~1 MB, so the
  dashboard paints far faster on mobile.

## 0.10.1

- **Fix: add-on failed to start after updating to 0.9.8 (AppArmor).** The custom AppArmor
  profile introduced earlier was too strict — it granted only execute (not read) on the
  s6-overlay boot chain, so the container's own `/init` script could not be opened
  (`can't open '/init': Permission denied`) and the add-on would not start after an update.
  The profile is now based on Home Assistant's reference add-on profile (broad `file`/
  `capability` access so the supervision tree and bashio always boot), while still denying
  the escalation primitives that carry real value: **no mount, no ptrace, no raw packet
  sockets**, and a constrained outbound network. The Supervisor security rating is unchanged
  (still **8/8**). CI now compiles the profile with `apparmor_parser` so a broken profile
  can't ship again. Thanks to @Dutchy-79 for the report (#12).

## 0.10.0

- **Read-only status panel in the sidebar (ingress)** (ported from the A290). The add-on now
  serves a small **at-a-glance panel** — battery, range, charging, plug, climate, charge
  limits, diagnostics — straight from the Home Assistant sidebar, no dashboard required. It is
  **read-only** and **auth-gated by Home Assistant** (ingress), served by the poller's own HTTP
  server, so it needs **no extra Supervisor permissions** and stores **no credentials or raw
  GPS**. _(This also takes the Supervisor security rating from 6 to 8.)_ Mirrors
  **a290-ha-addon v1.5.0**.

## 0.9.8

- **Auto-deployed dashboards are now pinned to the release** (ported from the A290). When the
  add-on installs a dashboard it rewrites the fetch/CDN refs to this release's **`v<version>`
  git tag** (created by the release workflow) instead of `@main`, so a deployed dashboard is
  **reproducible** and can't shift under you when `main` moves. Dev/untagged builds still use
  `@main`. Mirrors **a290-ha-addon v1.4.8**.

## 0.9.7

- **Pre-built, signed images — faster, more reliable installs** (ported from the A290). The
  add-on is now published as a **multi-arch image** (`amd64` + `aarch64`) to **GHCR**, built
  and **Cosign-signed** (keyless OIDC) by a new `release` workflow on every version-bump merge
  to `main`. The Supervisor now **pulls** the image (via the new `image:` in `config.yaml`)
  instead of **building it on your device**. Each release also gets a **`v<version>` git tag +
  GitHub Release**. Mirrors **a290-ha-addon v1.4.7**.

## 0.9.6

- **Bubble dashboard — location parity** (ported from the A290). The **Vehicle Status** pop-up
  now shows the car **map** below its LOCATION text, and the **Location** pop-up gains the
  yellow **LOCATION** separator heading for parity with the other sections. Reuses the existing
  map/separator cards — no new dependencies. Re-deploy the bubble dashboard (or set
  `redeploy_dashboard: true` once) to pick it up. Mirrors **a290-ha-addon v1.4.6**.

## 0.9.5

- **Custom AppArmor profile — raises the Supervisor security rating to 6.** Ships
  `apparmor.txt`, confining the poller to the files (read-only system + `/app`, read-write
  `/data`) and network (outbound TLS/DNS/MQTT and the health-port bind) it actually needs —
  no mount, ptrace, raw sockets, or writes outside `/data`. (Rating 5 → 6.)
- Mirrors **a290-ha-addon v1.4.5**.

## 0.9.4

- **Guard `dashboard_url_path` against overwriting a built-in Home Assistant panel.** Before
  auto-deploying, the add-on now validates the configured path (lowercase slug, must contain
  a hyphen, and not a reserved HA path such as `energy` / `lovelace` / `developer-tools`) and
  **skips with a clear log line** instead of pushing a Lovelace config to it. Mirrors
  **a290-ha-addon v1.4.4**.

## 0.9.2

- **Privacy:** the account **password is added to the `debug_dump` redaction list** so it can
  never appear unmasked in a dump. (The account id was already logged only at `debug`.)
- **Fix the "Data Stale" dashboard pop-up** to point at the **add-on Log** and a restart
  instead of a non-existent `Auto-Reauth (8)` automation / `/config/renault_cli.log` — copy
  inherited from the old CLI-based predecessor and wrong for this add-on.
- **Bubble dashboard:** removed a redundant full-size background image from the **main menu**
  pop-up — it duplicated the page background and could render as a broken strip on first load.
- **Docs:** added a **"Before you start"** prerequisites section to `DOCS.md` so the required
  HACS frontend cards are installed **before** a dashboard is deployed.
- Mirrors **a290-ha-addon v1.4.2**.

## 0.9.1

- **Fix dashboard text truncation on phones, with consistent typography** (ported from the
  A290). Tile labels and section headers were cut off on narrow screens (especially 360px
  Samsungs). Both dashboards now **wrap that text on clean word breaks** instead of clipping,
  and the **font and sizes are now identical on every screen** — the responsive `@media` rules
  that changed fonts/sizes between phone and desktop have been removed. See the
  [mobile preview](docs/dashboards-on-mobile.md).
- **Automated responsive UI testing in CI.** New `ui-tests/` harness renders the bundled
  dashboards in a real Home Assistant (custom cards loaded) across the **top mobile device
  sizes** (iPhone 15 Pro Max/Pro/15/SE, Pixel 8/7a, Galaxy S24/S23/A54, + a 360px narrow
  bound) and **fails on any text truncation or broken card**, saving a screenshot per device
  as a CI artifact. Runs as the **UI Tests** workflow whenever the dashboards change.

## 0.9.0

- **Set the charge limits from Home Assistant.** SOC Min/Max Target are now **writable
  `number` sliders** (`number.r5_soc_min_target` 15–45 %, `number.r5_soc_max_target`
  55–100 %) instead of read-only sensors. Moving a slider writes both limits to the car via
  `renault-api`'s `set_battery_soc` (the `soc-levels` endpoint); the unchanged limit is read
  back first and re-sent. Published only where the car supports `soc-levels`, and optimistic
  so the slider reflects the new value immediately. Ported from the Alpine A290 — keeps the
  two add-ons in sync.
- **`debug_dump` now covers the full endpoint set.** Added the previously-missing readable
  endpoints — `charges` (real charge-session history), `car-adapter` (vehicle spec), the R5-only
  `alerts`, plus `hvac-history` / `hvac-sessions` so the dump documents what's forbidden too.
  Date-ranged (`charges`, `charge-history`) probed over the last 30 days; `alerts` is path-
  resolved and raw-GET. Use it to see what `charges` / `alerts` return before building on them.
- **Container health endpoint + `HEALTHCHECK`** (ported from the A290 — closes a parity gap).
  A tiny `/healthz` server runs on the poll loop and a Dockerfile `HEALTHCHECK` polls it, so a
  **deadlocked event loop** (which the in-loop logic can't catch) now marks the container
  unhealthy and the Supervisor **restarts** it, instead of the add-on silently going stale.
- **Poll-loop robustness (A290 parity).** Each `poll_once` is now wrapped in
  `asyncio.wait_for`, so a single hung API call can't stall the loop indefinitely (it's
  treated as a failed poll and retried with backoff). Charge-limit writes are also
  **serialised** (a lock), so adjusting both sliders quickly can't clobber a limit.

## 0.8.2

- Refine 0.8.1: only drop the `distance` device_class when the unit is **miles**
  (`locale: en_GB`); for km it's kept, so the sensors retain distance semantics/statistics.

## 0.8.1

- Fix **Battery Autonomy / Vehicle Mileage shown in km even with `locale: en_GB`** (ported
  from the A290). Those sensors carried `device_class: distance`, so Home Assistant on a
  metric unit system converted the add-on's miles back to km for display. Dropped the
  `distance` device_class on both so the locale-derived unit shows as-is.

## 0.8.0

- **`deploy_dashboard: both`** — deploy the standard _and_ Bubble dashboards in one go. The
  standard dashboard lands at `dashboard_url_path`; the Bubble one at the same path with
  `-bubble` appended (e.g. `renault-5-bubble`). Each is still create-once (left alone unless
  `redeploy_dashboard: true`), and the Zen Dots font resource is registered once per run.
  Brings the R5 add-on to parity with the Alpine A290.

## 0.7.0

Quality + documentation pass.

- **Test coverage raised to ~99%** (was 54%): a new `test_runtime.py` exercises the poll
  loop (success + failure branches), the MQTT plumbing and reconnect callbacks, command
  dispatch + debounce, the debug dump, account resolution, every `poll_once` degradation
  path, and the whole dashboard-deploy WebSocket flow. CI now enforces a **90% floor**
  (`--cov-fail-under=90`) and lints the tests too, so no commit can silently regress below it.
- **Docs corrected against the running add-on.** Home Assistant derives entity_ids from the
  device name + friendly name (the discovery `object_id` is ignored), so DOCS.md now lists
  the real ids — `device_tracker.r5_location` (not `renault_5_location`),
  `sensor.r5_outside_temperature`, `…_last_charge_duration` / `…_soc_recovered` /
  `…_energy_recovered`, and `binary_sensor.r5_plug_state_suspect` — verified against the
  live A290 entity registry. README's HACS-card matrix is fixed (Browser Mod is
  standard-only; Button Card is needed by both) and the test-mode entity names corrected.
- **README shields** — CI status, the enforced coverage floor, Home Assistant add-on,
  supported architectures, and MIT licence.

## 0.6.0

Review follow-ups (reliability + supply-chain hygiene).

- **Atomic state file** — `state.json` is written to a temp file then `os.replace()`d, so a
  kill mid-write never corrupts charge-session history.
- **MQTT resilience** — `on_connect`/`on_disconnect` callbacks re-subscribe and re-announce
  `online` after a broker restart (it went silently stale before); bounded reconnect backoff
  (1–120 s) and a 30 s keepalive.
- **Command debounce** — a repeated button press within 5 s is ignored, so a double-tap can't
  fire the car action twice.
- **Deploy hardening** — the dashboard WebSocket calls have a per-receive timeout (an
  unexpected frame can't hang the deploy); the dashboard fetch ref is now `R5_ADDON_REF`
  (default `main`) so it can be pinned to a release tag for a reproducible deploy.
- **Supply chain** — every GitHub Action in CI is pinned to a commit SHA (was mutable tags).
- **Observability** — the per-poll log now reports how long the poll took.
- **CI** — added a coverage gate (`--cov-fail-under=50`) so coverage can't silently regress.

## 0.5.0

Review fixes (security / privacy / reliability / QA) before first release.

- **Privacy: `debug_dump` hardened.** Dropped the location, contracts and notification-settings
  endpoints from the dump (location/contact/account PII, no diagnostic value); the redactor now
  masks identifiers held as numbers and recurses lists; expanded the masked-key set
  (gigyaId/personId/iccid/imei/contractId/account/postcode/city/GPS); it now runs **once per
  restart** (not every poll) and the log line warns it may contain personal data — don't paste
  it publicly. The auto-discovered account id is no longer logged at INFO.
- **Reliability: exponential backoff** on consecutive poll failures (capped at 30 min) instead of
  a flat-interval re-auth loop; signal handlers are registered **before** the blocking startup
  work so shutdown is honoured during boot.
- **Correctness:** `detect_plug_suspect` now takes the decoded `PlugState` (was a raw int that
  would silently break on a library type change); fixed the success-log line that always printed
  `None` for plug status (`plug_status` → `charger_plug_status`).
- **Tests:** added a `poll_once` integration test (every sensor key is produced; graceful
  degradation when an endpoint fails) and redaction edge cases (numeric ids, secret-as-number,
  lists). 44 pass.

## 0.4.0

- **Pick your car's trim/colour from a dropdown** — new `car_render` option (default
  Pop Yellow Techno). When the add-on auto-deploys a dashboard it serves the matching
  render from the repo CDN, so there's nothing to copy or hand-edit. All 22 R5 renders
  (Evolution / Iconic / Roland Garros / Techno × colours) are selectable; change it and
  re-deploy (`redeploy_dashboard: true`) to update. Manual installs can still swap the
  images by hand — see [`dashboards/INSTALLATION.md`](dashboards/INSTALLATION.md#customising-your-r5-trim--colour).

## 0.3.0

- **Refresh Location button** (`button.r5_refresh_location`) — the R5 supports
  `actions/refresh-location`, so the add-on now asks the car to push a fresh GPS fix.
  Gated like the other controls; appears only where the platform supports it.
- **Debug mode** — set `debug_dump: true` on the Configuration page and each poll logs
  the **full raw payload of every readable API endpoint** (details, battery, soc, cockpit,
  hvac, location, charge-schedule, charge-mode, charging-settings, tyre-pressure,
  lock-status, res-state, contracts, notifications) to the add-on **Log**. Identifiers
  (VIN, account id, registration, contact fields) and your configured username are
  redacted; telemetry is kept. Turn it off when you're done — it's verbose.

## 0.2.0

Ports the A290 add-on's reliability/maintainability improvements so the two stay in sync.
No entity, command-topic or config change — existing dashboards are unaffected.

- **Gate every control button on `supports_endpoint()`** (the new `ACTION_BUTTONS` table).
  A button is published only when the car supports its action endpoint, and any retained
  config is cleared otherwise — so a control the platform forbids never lingers. All five
  (charge-start/horn/lights/HVAC start+stop) are supported on the R5, so this is a safety
  net; it also keeps parity with the A290, where charge-start is forbidden and hidden.
- **Reuse one cached login across polls** (`VehicleSession`) instead of a full Gigya
  re-auth every cycle (~288/day at the default interval). Tokens are refreshed by
  `renault-api`; the cached login is dropped after any failed poll so it self-heals.
- **MQTT command handling is now generic** — a single `renault_5/cmd/#` subscription
  dispatches presses via `COMMAND_ACTIONS`. Same entity IDs and command topics as before.
- **Add a `pytest` suite (`renault_5/tests/`) and a CI Tests job**; pin `paho-mqtt==2.1.0`
  and `PyYAML==6.0.3` (were `>=`) for reproducible builds.

## 0.1.0

- Initial release. A maintained MQTT data layer for the **Renault 5 E-Tech**, ported
  from the Alpine A290 add-on (the two share the CMF-BEV / KCM platform).
- Polls the Renault/Kamereon API via the `renault-api` library — battery-status,
  cockpit, HVAC, location, ev/settings (preconditioning), ev/soc-levels, plus optional
  charge-mode and tyre-pressure (gated on `supports_endpoint`) — and publishes
  `sensor.r5_*` / `binary_sensor.r5_*` entities over **MQTT auto-discovery**. No venv,
  CLI, shell scripts or `secrets.yaml`.
- Entity names follow Topolino65's `renault-5-dashboard-view`, modernised: no legacy
  `_api`/`_mi` suffixes, and **locale-aware units** (miles for `en_GB`, km elsewhere).
- Native command buttons: **Start Charging**, **Flash Lights**, **Sound Horn**, **HVAC
  Start**, **HVAC Stop** — all sent directly via `renault-api`, so the **official Renault
  integration is not required** for any dashboard control. HVAC-start uses the car's
  preconditioning temperature (fallback 21°C). Plus charge-session tracking (last-charge
  stats,
  charge-type classification), plug stuck-detection, and health sensors (auth-failure,
  data-stale). State persists to `/data/state.json`.
- **Cabin Temperature** (`internalTemperature`) is published — the R5 populates it
  (unlike the A290), though often only shortly after HVAC activity.
