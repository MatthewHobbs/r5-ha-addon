# Renault 5 — Home Assistant app + dashboards

[![CI](https://github.com/MatthewHobbs/r5-ha-addon/actions/workflows/ci.yaml/badge.svg)](https://github.com/MatthewHobbs/r5-ha-addon/actions/workflows/ci.yaml)
[![Version](https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fraw.githubusercontent.com%2FMatthewHobbs%2Fr5-ha-addon%2Fmain%2Frenault_5%2Fconfig.yaml&query=%24.version&label=version&color=41BDF5)](renault_5/config.yaml)
[![License: MIT](https://img.shields.io/github/license/MatthewHobbs/r5-ha-addon?color=blue)](LICENSE)
[![Home Assistant App](https://img.shields.io/badge/Home%20Assistant-App-41BDF5?logo=home-assistant&logoColor=white)](https://www.home-assistant.io/addons/)
[![Architectures](https://img.shields.io/badge/arch-amd64%20%7C%20aarch64-informational)](renault_5/config.yaml)

[![Open your Home Assistant instance and add this app repository.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FMatthewHobbs%2Fr5-ha-addon)

This app logs in to your car's **My Renault** account, reads its data (battery, charging,
location, climate) every few minutes, and shows it in Home Assistant — you enter your login
once on the Configuration page, no files to edit.

A maintained Home Assistant app for the **Renault 5 E-Tech**. Its real purpose is to be
an **updated data layer** for
[**Topolino65/renault-5-dashboard-view**](https://github.com/Topolino65/renault-5-dashboard-view)
— full credit to [Topolino65](https://github.com/Topolino65) for the original dashboards, assets and design.

It replaces that project's fragile `venv` + `renault-api` CLI + shell-script data layer with
a proper **Home Assistant app** that polls the
[Renault/Kamereon API](https://github.com/hacf-fr/renault-api) and publishes
`sensor.r5_*` entities over **MQTT auto-discovery**. These entity ids are the app's own:
Topolino65's dashboards use differently named entities (template sensors ending `_api` and
`script.` controls), so they **do not bind to this app** without editing.

The entities appear under the **R5** device like any other; for a ready-made view, use the
app's **bundled dashboards** (`deploy_dashboard: standard` by default for new installs): a
**modified version of Topolino65's UI**, built for these entities and ported from the maintainer's
[Alpine A290 app](https://github.com/MatthewHobbs/a290-ha-addon) (the R5 E-Tech and Alpine
A290 share the same Renault EV platform).

| Standard dashboard                                                                                 | Bubble dashboard                                                                               | Smart Charging                                                                                       |
| -------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| [![Standard dashboard](docs/screenshots/standard-iphone-15-pro.png)](docs/dashboards-on-mobile.md) | [![Bubble dashboard](docs/screenshots/bubble-iphone-15-pro.png)](docs/dashboards-on-mobile.md) | [![Smart Charging](docs/screenshots/smart-charging-iphone-15-pro.png)](docs/dashboards-on-mobile.md) |

> The bundled dashboards start from Topolino65's design; where they go **beyond** it (the Smart
> Charging tab/block) that's the add-on **mirroring the Alpine A290** — not Topolino65's work.

Every control is sent **natively** by the app (charge, lights, horn, HVAC, refresh
location) — **you do not need Home Assistant's `renault` integration**.

> [!IMPORTANT]
> **Untested on an actual Renault 5 — I don't own one.** I drive an **Alpine A290**, and
> this app is back-ported from the [A290 app](https://github.com/MatthewHobbs/a290-ha-addon),
> which _does_ work on my car. The R5 E-Tech and A290 share the same Renault EV platform, so
> this **should** work on an R5 — but I can't verify it on real hardware. Please give it a
> go and **[open an issue](https://github.com/MatthewHobbs/r5-ha-addon/issues)** to let me
> know whether it does or doesn't. I'm very happy to work with an R5 owner to fix anything
> that doesn't.

## What's here

- **The app:** [`renault_5/`](renault_5/) — the MQTT data layer + control buttons.
  See [`renault_5/DOCS.md`](renault_5/DOCS.md) for the full entity/option list.
- **The dashboards:** [`renault_5/dashboards/`](renault_5/dashboards/) — a **standard** dashboard
  (`front-end.txt`) and a **Bubble Card** dashboard (`front-end-bubble.txt`), both fed by
  the app. The app can install either — or **both** — for you
  (`deploy_dashboard: standard|bubble|both`), or copy them in manually. Assets (R5 renders,
  map markers, Zen Dots font) live under `renault_5/dashboards/`. To show the render matching your
  trim/colour, see
  **[Installation and customisation](renault_5/dashboards/INSTALLATION.md)**; the
  **[User Guide](renault_5/dashboards/USER-GUIDE.md)** explains the tiles. Both are built for phones and
  [**verified on the top mobile devices**](docs/dashboards-on-mobile.md) by CI.

## Requirements

**Home Assistant 2026.8.1 or newer.** The app is tested against that version and against the
current stable release; the Supervisor will not install or update it on anything older.

Install these **before** the dashboards will render correctly.

### Apps (Settings → Apps)

| Dependency                | Why                                                     | Required?   |
| ------------------------- | ------------------------------------------------------- | ----------- |
| **Mosquitto broker**      | The MQTT broker the app publishes to (auto-discovered). | ✅ Required |
| **Renault 5** (this repo) | The data layer + control buttons.                       | ✅ Required |

### Frontend cards (via [HACS](https://hacs.xyz) → Frontend)

The dashboards are built from custom Lovelace cards. Install **HACS** first, then:

| Card (HACS name)                               | Used by                                                          | Required?             |
| ---------------------------------------------- | ---------------------------------------------------------------- | --------------------- |
| **card-mod** (`thomasloven/lovelace-card-mod`) | styling/fonts on **both** dashboards                             | ✅ Required (both)    |
| **Mushroom** (`piitaya/lovelace-mushroom`)     | most **standard** tiles; a few on Bubble                         | ✅ Required (both)    |
| **Button Card** (`custom-cards/button-card`)   | tiles on the **standard** dashboard (one on Bubble)              | ✅ Required (both)    |
| **Browser Mod** (`nielsfaber/browser_mod`)     | the tap-to-open diagnostic pop-ups on the **standard** dashboard | ✅ Standard (pop-ups) |
| **Bubble Card** (`Clooos/Bubble-Card`)         | the **Bubble** dashboard (incl. its own pop-ups)                 | ◻️ Bubble only        |

The car's location uses Home Assistant's **built-in `map` card** — no map plugin or API
key needed.

### Optional (not required to run)

- **Test-mode preview** — the charge-simulation panels (`input_boolean.r5_test_mode`,
  `input_button.r5_test_charge_run`, `binary_sensor.r5_test_show_panel`,
  `sensor.r5_test_ends_countdown`, `sensor.r5_test_panel_hide_countdown`, and the simulated
  last-charge values `sensor.r5_test_last_charge_*` / `sensor.r5_test_charge_*`).
  A small HA helper/template package; without it the test panels and the Run Test Charge
  button stay hidden. Install the bundled `renault_5/dashboards/Packages/r5_test.yaml`
  manually as described in [Optional extras](renault_5/dashboards/INSTALLATION.md#optional-extras).
- **Pretty location** — `sensor.r5_pretty_location` ("Driveway / Home / town"), a template
  sensor with an optional [`places`](https://github.com/custom-components/places)
  integration. Install the bundled `renault_5/dashboards/Templates/r5_pretty_location.yaml`
  manually using the same guide. Without it the location card shows the raw tracker.

## Install

1. **Install the dependencies first** — so a card dashboard (Topolino65's or a bundled one)
   renders immediately instead of as "custom element doesn't exist":
   - **Mosquitto broker** (Settings → Apps → App Store) — the app auto-discovers it.
   - **[HACS](https://hacs.xyz)** and the frontend cards from [Requirements](#requirements)
     above (card-mod, Mushroom, Button Card, Browser Mod, plus Bubble Card for the bubble
     dashboard).
2. **Add the app repo + install it:** Settings → Apps → App Store → ⋮ →
   **Repositories**, add `https://github.com/MatthewHobbs/r5-ha-addon`, then install the
   **Renault 5** app.
3. **Configure + start:** on the **Configuration** tab set your My Renault
   `username`/`password`, `vin`, `locale`, `battery_capacity_kwh` (and `account_id` only if
   you have multiple accounts — it's auto-discovered otherwise), then **Start**. The
   `sensor.r5_*` / `binary_sensor.r5_*` entities and `button.r5_*` controls appear under an
   **R5** device within a minute.
4. **Get a dashboard:** new installs deploy the standard dashboard on first start. Choose
   `bubble` or `both` in `deploy_dashboard` and restart to use another layout. Switching an
   existing dashboard to `bubble` also needs `redeploy_dashboard: true` for one restart, then
   restore `false`; this overwrites layout edits. Existing users
   who selected `none` keep `none`; set it explicitly to opt in. For manual setup, select
   `none` before first start and follow the [installation guide](renault_5/dashboards/INSTALLATION.md). With
   `both`, the standard dashboard lands at your `dashboard_url_path` and the bubble one gets a
   `-bubble` suffix (e.g. `renault-5` and `renault-5-bubble`).

## What it provides

- **Sensors:** battery level/range/temperature, charge rate/remaining/flap/plug/status,
  cabin + outside temperature, HVAC (climate) status/threshold, preconditioning, State of
  Charge (SoC — how full the battery is, as a %) min/max, mileage, last-charge stats,
  GPS/HVAC/battery last-activity, and health (`api_auth_failure`, `data_stale`,
  `plug_state_suspect`).
- **Location:** `device_tracker.r5_location`.
- **Native controls (no Home Assistant `renault` integration):** `button.r5_start_charging`,
  `…_flash_lights`, `…_sound_horn`, `…_start_air_conditioner`, `…_stop_air_conditioner`,
  `…_refresh_location` (opt-in: `enable_refresh_location`) — each gated on what the platform
  supports.
- **Debug:** set `debug_dump: true` to log every readable API endpoint (secrets redacted)
  to the app Log — the redacted way to inspect the API. `log_level: debug` does not show
  API responses: the app keeps the `renault-api` library's own raw, unredacted debug output
  out of the Log.

## Renault 5 API support

What the Renault 5 E-Tech (model `R5E1VE`) exposes through the Renault/Kamereon API. The
app probes `supports_endpoint()` at startup and only publishes what's available, so a
control the platform forbids is never shown.

| Feature                                    | Endpoint                                   | Renault 5                                                          |
| ------------------------------------------ | ------------------------------------------ | ------------------------------------------------------------------ |
| Battery / charge / plug status             | `battery-status`                           | ✅                                                                 |
| Mileage                                    | `cockpit`                                  | ✅                                                                 |
| HVAC + outside temperature                 | `hvac-status`                              | ✅                                                                 |
| Charge target / min SoC (read **and** set) | `soc-levels`                               | ✅                                                                 |
| Preconditioning + heated seats             | `ev/settings` (`charge-schedule`)          | ✅                                                                 |
| GPS location                               | `location`                                 | ✅                                                                 |
| Start charging                             | `actions/charge-start`                     | ✅ (KCM via-settings) — see note                                   |
| Sound horn                                 | `actions/horn-start`                       | ✅                                                                 |
| Flash lights                               | `actions/lights-start`                     | ✅                                                                 |
| Start / stop climate                       | `actions/hvac-start` · `actions/hvac-stop` | ✅                                                                 |
| Refresh location                           | `actions/refresh-location`                 | ✅ opt-in (off by default — can replace the car's stored position) |
| Stop charging                              | `actions/charge-stop`                      | ❌ not exposed — stop at the charger                               |
| Tyre pressure (TPMS)                       | `pressure`                                 | ❌ forbidden                                                       |
| Charge mode                                | `charge-mode`                              | ❌ forbidden                                                       |

✅ supported · ❌ Renault forbids it (or doesn't expose it) on the R5

> Set `debug_dump: true` to log the decoded response of every readable endpoint (secrets
> redacted) if Renault changes what the platform exposes.
>
> **Start Charging** is the same call as on the
> [Alpine A290 app](https://github.com/MatthewHobbs/a290-ha-addon) this is ported from: it
> starts a charge by switching off the car's own charge programs. On an A290 whose charging is
> scheduled externally (Octopus Intelligent) that did nothing. The R5 goes through identical library code, so expect the
> same there; this has not been tested on an R5.

## Credits

Original dashboards, assets (car renders, map markers, fonts) and concept by
[**Topolino65**](https://github.com/Topolino65)
([renault-5-dashboard-view](https://github.com/Topolino65/renault-5-dashboard-view)),
MIT-licensed. This project is an independently-maintained continuation; the original
copyright is retained in [LICENSE](LICENSE).
