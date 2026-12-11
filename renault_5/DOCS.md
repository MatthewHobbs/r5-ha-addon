# Renault 5 app

Logs in to your **My Renault** account, reads your car's data (battery, charging, location,
climate) every few minutes, and publishes it to Home Assistant — you enter your login once
on the Configuration page, no files to edit.

Polls your **Renault 5 E-Tech** through the Renault/Kamereon API and publishes its data
to Home Assistant via MQTT auto-discovery.

## What it looks like

The app can auto-deploy a ready-made, phone-friendly dashboard (standard and/or a Bubble Card
version). With the optional `charger_*` options set, a **Smart Charging** section is added.

| Standard dashboard                                                                                                                 | Bubble dashboard                                                                                                               | Smart Charging                                                                                                                              |
| ---------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- |
| ![Standard dashboard](https://raw.githubusercontent.com/MatthewHobbs/r5-ha-addon/main/docs/screenshots/standard-iphone-15-pro.png) | ![Bubble dashboard](https://raw.githubusercontent.com/MatthewHobbs/r5-ha-addon/main/docs/screenshots/bubble-iphone-15-pro.png) | ![Smart Charging pop-up](https://raw.githubusercontent.com/MatthewHobbs/r5-ha-addon/main/docs/screenshots/smart-charging-iphone-15-pro.png) |

_(Rendered by the UI-test harness with sample data — no real account or location data.)_

**What this app is really for.** Its primary purpose is to be an **updated, maintained
data layer** for the Renault 5, replacing the fragile `venv` +
`renault-api` CLI + shell-script layer behind [Topolino65](https://github.com/Topolino65)'s
[renault-5-dashboard-view](https://github.com/Topolino65/renault-5-dashboard-view). Its
`sensor.r5_*` entity ids are its own: Topolino65's dashboards use differently named entities
(template sensors ending `_api` and `script.` controls), so they **do not bind to this app**
without editing.

**For a ready-made view, use the bundled dashboards.** The entities appear under the **R5**
device (and in the app's status panel) either way; the app can also auto-deploy a dashboard for you
(`deploy_dashboard`): a **modified version of Topolino65's UI**, built for these entities and
adapted from the maintainer's [Alpine A290 app](https://github.com/MatthewHobbs/a290-ha-addon)
(the R5 and A290 share the same Renault EV platform).

> **A note on the bundled dashboards:** they start from Topolino65's design, but where they
> go **beyond** it (e.g. the Smart Charging tab/block below) that's the add-on **mirroring the
> functionality built for the Alpine A290** — not part of Topolino65's original work. Full
> credit to Topolino65 for the base; the extensions are the add-on's own.

## Before you start — install these first

It needs **Home Assistant 2026.8.1 or newer** (tested at that version and at the current stable
release). The app only needs the **Mosquitto broker** app (its MQTT connection is auto-discovered
from it). It publishes the entities under an **R5** device; for a ready-made view, use one of
this app's **bundled dashboards**: set `deploy_dashboard` to `standard`, `bubble`, or `both`
(new installs default to `standard`; an existing `none` selection stays `none`).

If you use a card-based dashboard you must **first install its frontend cards via
HACS → Frontend** — otherwise it renders as _"Custom element doesn't exist"_ with broken tiles.
For the bundled dashboards:

| Install via HACS → Frontend | Needed for                                    |
| --------------------------- | --------------------------------------------- |
| **card-mod** + **Mushroom** | both bundled dashboards                       |
| **Button Card**             | **both** bundled dashboards                   |
| **Browser Mod**             | pop-ups on the **standard** bundled dashboard |
| **Bubble Card**             | the **bubble** bundled dashboard only         |

Install Mosquitto (and, if you enable a bundled dashboard, the cards above) **before first
start**, so everything renders correctly the first time.

### Finding your VIN and account id

- **VIN** (required): the 17-character vehicle identification number — on your **My Renault**
  app (vehicle details), your registration document (V5C), or the windscreen base. Enter it
  in **uppercase**.
- **account id** (optional): leave it **blank** and the app auto-discovers your
  My Renault/Kamereon account on login. Only set it if you have multiple accounts and need to
  pin a specific one.

## Configuration

| Option                     | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `username`                 | Your **My Renault** app email.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `password`                 | Your My Renault app password.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `account_id`               | Your Kamereon account id. **Optional** — leave blank to auto-discover it.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `vin`                      | Your vehicle VIN (uppercase).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `locale`                   | Pick from the dropdown (e.g. `en_GB`, `fr_FR`, `de_DE`). Sets the API region **and** the drive side — `en_GB`/`en_IE` ⇒ RHD, otherwise LHD (used for heated-seat mapping). Units follow the locale (**miles for `en_GB`**, km elsewhere).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `poll_interval`            | Seconds between polls (60–3600, default 300).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `battery_capacity_kwh`     | `52` or `40`. Must be set — the API reports capacity as 0; used to derive charge-session energy.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `stale_hours`              | How many hours the car may go without reporting before **Data Stale** turns on (1–48, default **36**). This measures the age of the reading the car last sent (`…_battery_last_activity`), not how recently the add-on polled — see [When the values actually update](#when-the-values-actually-update). **36 hours is deliberately longer than a normal parking gap**: the car only reports when it is powered off at the end of a journey, so a shorter threshold turns this on every night for a car that is simply parked. The same threshold also drives **Poll Failing**, which turns on when the add-on itself has not reached Renault for this long.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `publish_location`         | `true` by default — publishes the car's GPS as `device_tracker.r5_location`. Set `false` and the app fetches no location, publishes no `device_tracker`, clears any previously-retained GPS off the MQTT broker (the tracker's discovery config and its `location/attributes`/`location/state` topics are all cleared), and removes the **Refresh Location** button (its command is ignored too) — for a zero location footprint. `gps_precision` (below) only applies when this is `true`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `enable_refresh_location`  | `false` by default, and you should usually leave it off. It shows the **Refresh Location** button, which asks the car for a fresh GPS fix. **On a parked car this can be destructive:** the car is asleep and normally cannot get a fix, and its "no position" answer can then _replace_ the last known position that Renault holds — with a current timestamp, so it looks like fresh data. Only completing a journey restores it, which for a car you drive occasionally can mean weeks. Your car is not harmed, and Home Assistant hides the bad value — but Renault's own app shows no position until you next drive. This was established on an Alpine A290, which shares the R5's platform, and reported upstream as [hacf-fr/renault-api#2250](https://github.com/hacf-fr/renault-api/issues/2250); it has not been separately confirmed on an R5. There is also little to gain: the car only commits its position when you switch it off, so a parked car has nothing newer to give. While this is off, the button's command is ignored too (voice, automations and dashboards all use it), and an auto-deployed dashboard leaves out its **Refresh Location** tile. Turning this on requires `publish_location: true` as well. |
| `precondition_temperature` | Target cabin temperature (°C, 16–27) for **Start Air Conditioner**. Leave it empty (the default) to use the car's own preconditioning temperature, the one its schedule uses and the one the dashboard shows as \*Desired Temp\*.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `gps_precision`            | Decimal places the car's GPS is rounded to before publishing (1–6, default **4** ≈ 11 m). Coarsens the location on the retained MQTT topic for privacy; raise to 5–6 for a more precise map pin, lower to 2–3 for more privacy. Only relevant when `publish_location: true`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `log_level`                | `info` normally; `debug` adds the app's own diagnostic lines. To inspect API responses use `debug_dump` (below), which is redacted.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `debug_dump`               | `true` logs every readable API endpoint to the app Log **once per restart**. Redaction is **best-effort** — it masks IDs, credentials, contact fields, location, vehicle delivery/registration dates, privacy-mode settings and the build-spec render URLs — but can't guarantee every field, so treat the whole dump as personal data and **do not paste it publicly** (share privately if you need help). Off by default.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `deploy_dashboard`         | `standard` (default), `bubble`, `both`, or `none` for manual management. New installs auto-deploy the standard dashboard; existing users who opted for `none` keep that setting. Auto-installs the chosen dashboard(s) for you (CDN assets — nothing to copy into `/config/www`). Install the HACS cards first. With `both`, the standard dashboard lands at `dashboard_url_path` and the bubble one at the same path with `-bubble` appended.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `dashboard_url_path`       | URL slug for the deployed dashboard (default `renault-5`). With `deploy_dashboard: both` the bubble dashboard is installed at `<this>-bubble` (e.g. `renault-5-bubble`).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `redeploy_dashboard`       | Deployment is create-once: a dashboard that already exists is left untouched. `true` re-pushes the dashboard config on every start while it stays on (to pick up a layout update, or to switch an already-deployed `standard` to `bubble` at the same `dashboard_url_path`), overwriting your edits; set it back to `false` afterwards. Default `false` so your edits are never overwritten.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `car_render`               | The trim/colour render shown on the dashboard (e.g. `midnight-blue-iconic`), used when auto-deploying. Default `pop-yellow-techno`. See [Installation and customisation](https://github.com/MatthewHobbs/r5-ha-addon/blob/main/renault_5/dashboards/INSTALLATION.md#customising-your-r5-trim--colour).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `charger_smart_charge`     | _(optional)_ entity id of your EV charger's **smart-charge** switch — see [Smart Charging](#smart-charging-card) below.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `charger_bump_charge`      | _(optional)_ entity id of your charger's **bump/boost-charge** switch.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `charger_target_soc`       | _(optional)_ entity id of your charger's **charge-target %** number.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `charger_target_time`      | _(optional)_ entity id of your charger's **target-time** (ready-by) control.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `charger_dispatching`      | _(optional)_ entity id of any **on/off** entity that's `on` when electricity is cheap — drives the green "Off-peak now" / red "Peak rate" badge. An **off-peak tariff** sensor is the best fit; a `binary_sensor` or `calendar` both work.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |

## Personal data this add-on processes

The app is self-hosted — there's no central server, and the maintainer never receives your
data. Here's what it handles, and where it lives:

- **Credentials** — your My Renault username and password, entered on the Configuration page.
  Supervisor stores them in the app's options; they're used only to authenticate to the
  Renault/Kamereon API.
- **Vehicle identifiers** — your VIN and Kamereon account id.
- **Location** — the car's GPS, only when `publish_location: true` (the default). It's
  coarsened per `gps_precision` before being published to a **retained** MQTT topic, so the
  broker holds the last fix until it's overwritten or cleared — turning `publish_location`
  off clears it (see above).
- **Telemetry** — SoC, mileage, plug/charging status, climate schedule, and similar car data.
- **Where it's stored** — options in Supervisor; poll state in the app's `/data`; entity
  state in Home Assistant and on the MQTT broker. Nothing leaves your own Home Assistant +
  broker.
- **Logs** — normal logs never contain credentials. API/HTTP error strings are **redacted**
  (VIN and account id masked) before they're logged or shown on the status panel.
  `debug_dump: true` logs full API responses through a best-effort redactor (see above) —
  still don't paste those publicly. `log_level: debug` does not show API responses: the
  underlying `renault-api` library's own debug output is the raw, unredacted responses
  (including the car's exact GPS), so the app keeps it out of the Log at every level.

## Smart Charging card

If you control charging through a smart-charging integration — e.g. **[Octopus Energy /
Intelligent Octopus](https://github.com/BottlecapDave/HomeAssistant-OctopusEnergy)**, Ohme,
Zappi, Wallbox — you can show those controls on a bundled dashboard next to the car's data.
Set the `charger_*` options above to your charger's entity ids; leave them blank (the default)
and nothing is added. Each blank one is skipped, so you can map just the controls you have.
(This only affects the add-on's own bundled dashboards — it doesn't change Topolino65's.)
Where they appear depends on the dashboard:

- **Standard dashboard** — a **"Smart Charging"** block (a heading + Mushroom cards styled to
  match the Climate/Charging Presets — coloured icons, no light inputs) is inserted **directly
  beneath the Climate/Charging Presets** section, including the off-peak badge.
- **Bubble dashboard** — a **"Smart Charging"** tab is added to the main menu, opening a
  pop-up: smart/bump-charge as **compact toggles on one line**, a **charge-target slider**
  showing the live **%** with a marker at **80%** (the recommended target) to drag to, a
  **target-time dropdown**, and — if `charger_dispatching` is set — an **off-peak rate badge**
  (green **"Now: Off-peak"** / red **"Now: Peak rate"**) plus the cheap-window times in
  **24-hour** (e.g. `Off-peak 23:30–05:30`). The **Location** button moves to a full-width row.

Both are read-write — toggling a switch or moving the slider controls your charger directly.

**Filling in the entity ids.** Open **Developer Tools → States**, filter on `intelligent` (or
your charger's integration), and copy the exact ids. For Octopus Intelligent they look like
the example below — note `<charger-id>` is your **charger's serial** (a UUID), _not_ your
account number, and the domains differ:

```yaml
# <charger-id> is your charger's serial, e.g. 00000000_0009_4000_XXXX_XXXXXXXXXXXX
charger_smart_charge: switch.octopus_energy_<charger-id>_intelligent_smart_charge
charger_bump_charge: switch.octopus_energy_<charger-id>_intelligent_bump_charge
charger_target_soc: number.octopus_energy_<charger-id>_intelligent_charge_target
charger_target_time: select.octopus_energy_<charger-id>_intelligent_target_time
# Off-peak badge — point at your tariff's off-peak sensor (<meter-id> is your electricity
# meter serial, a different id from the charger above):
charger_dispatching: binary_sensor.octopus_energy_electricity_<meter-id>_off_peak
```

Paste each id exactly — a stray trailing space shows as **"Entity not found"**. The controls
are added when the dashboard is deployed, so set `redeploy_dashboard: true`, restart, then set it
back to `false` if you add the entities after the dashboard already exists.

## Status panel

The app adds a **read-only "Renault 5" panel to the Home Assistant sidebar**. It shows
the latest poll at a glance — battery, range, charging, plug, climate, charge limits
and diagnostics — without needing a dashboard. It is **read-only** (it never changes anything),
**auth-gated by Home Assistant**, and stores no credentials or precise location. The bundled
dashboards remain the richer view; the panel is the quick glance.

The panel's `GET /api/state` JSON (what it polls) is served on the app's health port.
Home Assistant ingress gates the panel UI, but the port itself sits on the app's container
network, so another app/container on the same Docker network could read `/api/state`
directly. It exposes vehicle **telemetry** (SoC, mileage, plug/charging status) but **no
credentials and no raw GPS**, and any error strings on it are redacted (no VIN/account id).

The buttons and number entities work by the app subscribing to `renault_5/cmd/#` on the
MQTT broker — anything able to publish to that topic can trigger a control (horn, lights,
climate, charge start, charge-limit sliders). That's inherent to MQTT discovery, not a
bug in the app; if your broker is shared with other apps or devices, restrict who can publish
to `renault_5/cmd/#` with a broker ACL.

A second press of the **same** button is ignored while the first is still being sent (which can
take up to a minute) and within 5 seconds of the first press; the app log says so. That way a
double-tap cannot send the car the action twice. A press that failed before reaching the car (for
example, the login to Renault failed) does not count, so you can retry straight away. Different
buttons are independent, and the charge-limit sliders are never ignored.

## Requirements

- The **Mosquitto broker** app (the MQTT connection is auto-discovered).

## When the values actually update

**Most of what this app shows is only refreshed when the car finishes a journey.** The add-on
polls Renault every `poll_interval` seconds, but the _car_ does not report continuously — it
commits a batch of data when it is **powered off** and then goes to sleep. Polling a sleeping car
returns the same trip-end values indefinitely.

Measured on the A290 twin (same CMF-BEV / KCM platform), parked after a drive that ended at
12:03 UTC — three separate endpoints all frozen within seconds of each other:

| Reading                                                | Last reported by the car |
| ------------------------------------------------------ | ------------------------ |
| Battery, range, plug/charging state (`battery-status`) | 12:03:20                 |
| Location / GPS (`location`)                            | 12:02:41                 |
| Climate (`hvac-status`)                                | 11:46:00                 |

Eight hours later, still parked, every one of those was unchanged.

**So a value that looks "stuck" on a parked car is almost always correct and simply
trip-end-old.** It will not move until the car is driven again. Specifically:

- **Mileage** and **Location** commit together when the car is powered off. They are trip-end
  events, not live telemetry — a parked car keeps serving its last committed position, which is
  why the map pin does not follow anything while the car sits.
- **Battery, range, plug and charging status** refresh while the car is _awake_ — for a couple of
  minutes after it is powered on, and during a charge session — then freeze with everything else
  once it sleeps.
- **Climate** (`hvac_last_activity`) updates when the climate system runs, including a remote
  preconditioning start.

`sensor.r5_battery_last_activity` always tells you when the **car** last reported. If it is old
while the add-on is still polling successfully, the add-on is working and the car has not reported
since — usually because it has not been driven.

`sensor.r5_last_successful_poll` tells you when the **add-on** last reached Renault, as distinct
from `…_battery_last_activity`, which is when the **car** last reported. If the first is recent
and the second is old, the add-on is working and the car has not reported since. The add-on cannot
tell that apart from the car's own link to Renault failing, which is why the dashboard tile says
**Last Seen** rather than guessing.

**`binary_sensor.r5_data_stale` measures the car, not the connection.** It turns on after
`stale_hours` without the car reporting — so a car parked overnight will show it on, and **that
is expected, not a fault**: the readings really are older than the threshold you set. It is
answering "how old is this data", which is the honest answer for a sleeping car. Raise
`stale_hours` if you would rather it tolerated your normal parking gap.

## Entities

Published via MQTT discovery under the **R5** device (entity_ids are built by Home
Assistant from the device name + the friendly name, so they read `sensor.r5_<name>`).
Names follow the [Topolino65](https://github.com/Topolino65) project (minus the legacy `_api`/`_mi` suffixes):

- Battery: `sensor.r5_battery_level`, `…_battery_autonomy`, `…_available_energy`,
  `…_battery_temperature`, `…_battery_last_activity`.
- Charging: `…_charger_status`, `…_charger_plug_status`, `…_charging_flap_status`,
  `…_charging_rate`, `…_charging_remaining_time`, `binary_sensor.r5_charging`.
- Climate: `…_cabin_temperature`, `…_outside_temperature`, `…_hvac_status`,
  `…_hvac_soc_threshold`, `…_preconditioning_temperature`, heated seat/wheel binaries.
- Trip / location: `…_vehicle_mileage`, `device_tracker.r5_location`,
  `…_gps_last_activity`.
- Charge limits (writable sliders, set via `set_battery_soc`):
  `number.r5_soc_min_target` (15–45 %), `number.r5_soc_max_target` (55–100 %). These are
  **`number.` sliders, not `sensor.`s** — if you upgraded from an early version that published
  them as sensors, delete the leftover `sensor.r5_soc_*_target` entities HA shows as
  _unavailable_ (Settings → Devices & Services → Entities → filter _Unavailable_).
- Scheduled charging (read from the car's settings — the programmed schedule, not a control):
  `…_charge_schedule_mode`, `…_scheduled_charge_start`, `…_scheduled_charge_duration`. Show
  _unavailable_ if the car has no schedule programmed.
- Scheduled climate / preconditioning: `…_climate_schedule_mode`, `…_climate_ready_time` (the
  days + times the cabin is set to be ready, e.g. `Mon 07:00, Fri 08:30`). Also read-only,
  _unavailable_ with no schedule set.
- Last charge: `…_last_charge_start/end`, `…_start_soc/end_soc`,
  `…_start_energy/end_energy`, `…_duration`, `…_soc_recovered/energy_recovered`,
  `…_average_power`, `…_type`. When the car exposes Renault's recent-charges history these
  use the **authoritative per-session record**; otherwise (or until the history posts a
  just-finished session) they fall back to figures worked out live from the battery polls,
  then settle on the official numbers. Automatic — no configuration needed. On a fresh install
  these read _unknown_ until the R5 completes its first charge.
- Health: `binary_sensor.r5_api_auth_failure`, `…_data_stale`, `…_plug_state_suspect`.
- Actions (6 native buttons — **no Home Assistant `renault` integration required**):
  **Start Charging**, **Flash Lights**, **Sound Horn**, **Start Air Conditioner** (to
  `precondition_temperature`, or to the car's own setting when the option is empty),
  **Stop Air Conditioner**, **Refresh Location** (`button.r5_start_charging` /
  `…_flash_lights` / `…_sound_horn` / `…_start_air_conditioner` /
  `…_stop_air_conditioner` / `…_refresh_location`). Each is gated on
  `supports_endpoint()`, so it only appears where the platform allows it. **Refresh
  Location is also opt-in** (`enable_refresh_location`, off by default) — see the option.

**Entity ids with an area prefix.** If the Renault 5 device was put in an area _before_ its
entities were first registered, Home Assistant named them after the area too
(`sensor.garage_r5_battery_level`), and the bundled dashboards, which use `sensor.r5_…`, show
those tiles as unavailable. Since 1.8.8 every entity is published with a pinned id, so this cannot
happen to a new install or a new entity, but Home Assistant never renames an entity it has already
registered. To repair an affected install either rename each prefixed entity to the pinned id
(Settings → Devices & Services → Entities → the entity → settings cog → _Entity ID_), which keeps
its history, or delete the Renault 5 device (Settings → Devices & Services → MQTT → the device →
_Delete_) and restart the add-on, which re-creates every entity under the pinned ids with fresh
history.

### Cabin temperature

The R5's HVAC (climate — heating / air-con) endpoint populates `internalTemperature`, but
often only shortly after HVAC/preconditioning activity — so `sensor.r5_cabin_temperature`
may read unavailable between sessions. That's expected.

### Self-contained — no Home Assistant `renault` integration

Every control on the dashboards is sent **natively** by the app: Start Charging, Flash
Lights, Sound Horn, HVAC Start, HVAC Stop and — if you opt in with `enable_refresh_location` —
Refresh Location. You do **not** need Home Assistant's `renault` integration installed. The only thing the platform doesn't expose is
**charge-stop**, so there's no charge-stop button. (HVAC-stop works but, per the platform,
can be flaky.)

**Start Charging may do nothing if your charging is scheduled outside the car.** It starts a
charge by switching off the car's **own** charge programs. On the Alpine A290, which uses the
same call, that was a no-op under Octopus Intelligent: the car stayed _Waiting to Charge_. The
R5 goes through identical code, so expect the same, though it hasn't been tested on an R5. With
external scheduling, start the charge from your charger or tariff instead (e.g. Octopus **Bump
Charge**).

The optional **test-mode** preview and **pretty-location** sensor ship in this repo under
`dashboards/Packages/` and `dashboards/Templates/`. They are not auto-deployed — merge them into
your HA config manually, only if you want those extras. See
[Installation](https://github.com/MatthewHobbs/r5-ha-addon/blob/main/renault_5/dashboards/INSTALLATION.md#optional-extras)
for setup and migration from bare `sensor.test_*` IDs, and the
[User Guide](https://github.com/MatthewHobbs/r5-ha-addon/blob/main/renault_5/dashboards/USER-GUIDE.md)
for the dashboard tiles. No Home Assistant `renault` integration is needed.

### Kamereon account id

Leave `account_id` blank and the app auto-discovers your My Renault/Kamereon account on
login. Only set it if you have multiple accounts and need to pin a specific one.

### If API Auth Failure turns on

Renault refused the sign-in. Check `username` and `password` on the Configuration tab and
restart. If they are right, Renault may require two-factor sign-in (an emailed code) for your
account: the app cannot complete that, so it keeps showing API Auth Failure and retrying.
