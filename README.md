<p align="center">
  <!-- Banner: upload assets/banner.png to the repo, then replace blancoGDPD/blanco-home-assistant. Use an absolute URL, not a relative path. -->
  <img src="https://raw.githubusercontent.com/blancoGDPD/blanco-home-assistant/main/assets/banner.png" alt="BLANCO" width="100%">
</p>

<p align="center">
  <strong>See the status of your BLANCO CHOICE.ALL, EVOL-S PRO and AQUA in Home Assistant, track your water consumption and get notified when a filter or CO2 cartridge needs attention.</strong>
</p>

<p align="center">
  <a href="https://github.com/blancoGDPD/blanco-home-assistant/releases"><img src="https://img.shields.io/github/v/release/blancoGDPD/blanco-home-assistant?style=flat-square&color=333399&label=Version" alt="Version"></a>
  <a href="https://github.com/blancoGDPD/blanco-home-assistant/issues"><img src="https://img.shields.io/github/issues/blancoGDPD/blanco-home-assistant?style=flat-square&color=333399&label=Issues" alt="Issues"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/blancoGDPD/blanco-home-assistant?style=flat-square&color=333399&label=License" alt="License"></a>
</p>

---

## What you get

| | |
|---|---|
| **Device status** | Online state, last message, active errors |
| **Consumables** | CO2 cartridge and filter fill level, remaining filter volume and days (AQUA) |
| **Water consumption** | Totals per water type, last dispensing, and consumption for today, this week, this month and this year |
| **Device settings** | Cold and hot water temperature, absence mode and child protection state |
| **Statistics** | Historical water consumption is imported into Home Assistant statistics |
| **Automations** | Build notifications and reminders on top of any value |

Values are refreshed every 30 seconds. Setpoints are read-only: changes are made in the BLANCO UNIT App.

## Supported devices

| Device | Notes |
|---|---|
| **CHOICE.ALL** | Cold and hot water, CO2, filter, absence mode, child protection |
| **EVOL-S PRO** | Cold water, CO2, filter |
| **AQUA** | Filter volume and days, consumption |

Your BLANCO device is switched on and connected to your Wi-Fi network.

## Requirements

- Home Assistant 2024.1 or newer
- A supported BLANCO device, switched on and connected to Wi-Fi
- The **BLANCO UNIT App** on your smartphone (iOS or Android). Your phone must be within Bluetooth range of the device during the initial setup.
- Your device credentials, found in the BLANCO UNIT App under device details or on the type plate:
  - **Serial number**: unique device identifier (e.g. `25C2211-63595`)
  - **Service code**: setup code used for authentication (e.g. `ABCD-1234`)

<!-- ha-marketplace:exclude-start -->
## Installation

The Marketplace has its own install button, so this section is only shown on GitHub.

[![Open your Home Assistant instance and open this repository in the Marketplace.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=blancoGDPD&repository=blanco-home-assistant&category=integration)
<!-- ha-marketplace:exclude-end -->

## Set up a device

1. Go to **Settings → Devices & Services** and click **Add Integration**. Search for **BLANCO** and select it.
   [![Open your Home Assistant instance and start setting up BLANCO.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=blanco)
2. Enter the **serial number** and **service code** of your device.
3. Open the **BLANCO UNIT App** within Bluetooth range of the device. The app shows an access request: confirm the Smart Home access. This is only required once, during initial setup.
4. Click **Submit** in Home Assistant. The integration authenticates with the BLANCO cloud server and creates all available sensors automatically. After a few seconds the device appears under **Settings → Devices & Services → BLANCO**.

After setup:

- The entry name updates to the device name (e.g. CHOICE.ALL) after the first data poll.
- Historical water consumption data is imported into Home Assistant statistics.
- Sensor values are refreshed every 30 seconds.

### Multiple devices

Each BLANCO device is set up as a separate entry. To add another device, start the setup again via **Add Integration → BLANCO** and enter the credentials of the new device. Devices update independently every 30 seconds and have separate sensors.

For example, a CHOICE.ALL in the kitchen and an AQUA in the office are two entries with their own serial number and service code.

### Remove a device

Go to **Settings → Devices & Services → BLANCO**, click the three dots (⋮) next to the device entry, select **Delete** and confirm. Removing a device automatically deregisters it from the BLANCO cloud server.

## Sensors at a glance

### Sensors

| Sensor | Unit | Description | Available on |
|---|---|---|---|
| Last seen | | Timestamp of last device message | All |
| Cold water temperature | °C | Cooling setpoint (4–10 °C) | CHOICE.ALL, EVOL-S PRO |
| Hot water temperature | °C | Heating setpoint (65–100 °C) | CHOICE.ALL |
| CO2 remaining capacity | % | CO2 cartridge fill level | CHOICE.ALL, EVOL-S PRO |
| Filter remaining capacity | % | Remaining filter capacity | CHOICE.ALL, EVOL-S PRO |
| Filter remaining volume | L | Remaining water volume (max 2000 L) | AQUA |
| Filter remaining days | days | Remaining runtime (max 120 days) | AQUA |
| Active errors | | Number of active device errors | All |
| Water consumption (total) | L | Cumulative total water dispensed | CHOICE.ALL, EVOL-S PRO, AQUA |
| Water consumption (still) | L | Cumulative still water dispensed | CHOICE.ALL, EVOL-S PRO |
| Water consumption (medium) | L | Cumulative medium water dispensed | CHOICE.ALL, EVOL-S PRO |
| Water consumption (classic) | L | Cumulative classic water dispensed | CHOICE.ALL, EVOL-S PRO |
| Water consumption (hot) | L | Cumulative hot water dispensed | CHOICE.ALL |
| Last dispensing | mL | Volume of most recent dispensing | CHOICE.ALL, EVOL-S PRO, AQUA |
| Consumption: today | L | Water dispensed today | CHOICE.ALL, EVOL-S PRO, AQUA |
| Consumption: this week | L | Water dispensed this week | CHOICE.ALL, EVOL-S PRO, AQUA |
| Consumption: this month | L | Water dispensed this month | CHOICE.ALL, EVOL-S PRO, AQUA |
| Consumption: this year | L | Water dispensed this year | CHOICE.ALL, EVOL-S PRO, AQUA |

### Binary sensors

| Sensor | Description | Available on |
|---|---|---|
| Connected | Device is online and reachable | All |
| Absence mode | Absence mode is currently active | CHOICE.ALL |
| Child protection | Hot water lock is active | CHOICE.ALL |
| Error | At least one active device error present | All |

## Example dashboard

<p align="center">
  <img src="https://raw.githubusercontent.com/blancoGDPD/blanco-home-assistant/main/assets/dashboard-custom.png" alt="Custom styled Home Assistant dashboard with BLANCO sensors: water today, CO2 and filter level, temperatures, consumption and water types" width="100%">
</p>

<p align="center">
  <sub>Example only, not part of the integration. Built with <a href="https://github.com/custom-cards/button-card">button-card</a> by RomRider (HACS), using custom card templates (e.g. <code>glass_title</code>), a custom theme and the sections layout. "Liters per day" uses helper entities created for this dashboard, the 2 L goal is a fixed value in the card.</sub>
</p>

<details>
<summary><strong>Standard cards version (screenshot and YAML)</strong></summary>

<br>

<p align="center">
  <img src="https://raw.githubusercontent.com/blancoGDPD/blanco-home-assistant/main/assets/dashboard-standard.png" alt="Dashboard built with standard Home Assistant cards: water today, CO2 and filter level, temperatures, consumption per day, water types and status" width="100%">
</p>

Built with built-in cards only (gauge, tile, entities, statistics graph). No custom cards or themes needed. "Liters per day" uses the long-term statistics of the total consumption sensor.

To use it, open your dashboard, click the three dots (⋮), choose **Edit Dashboard**, open the three dots again, select **Raw configuration editor** and paste this view under `views:`.

```yaml
# Standard Home Assistant cards only. No custom cards, no theme needed.
# Replace every YOURDEVICE with your device prefix, e.g. blanco_<your device id>.
# The 2 L daily goal (first gauge, "max") is an example. Change it to your own goal.
# "Liters per day" uses long-term statistics of the total consumption sensor.
- title: Water Bar
  path: water-bar
  icon: mdi:cup-water
  type: sections
  max_columns: 2
  sections:
    - type: grid
      cards:
        - type: heading
          heading: Today
          heading_style: title
          icon: mdi:cup-water
        - type: gauge
          entity: sensor.YOURDEVICE_water_today
          name: Water today (goal 2 L)
          min: 0
          max: 2
          grid_options:
            columns: 12
        - type: heading
          heading: Supplies
          heading_style: title
          icon: mdi:package-variant
        - type: gauge
          entity: sensor.YOURDEVICE_co2_rest
          name: CO₂ cartridge
          min: 0
          max: 100
          severity:
            red: 0
            yellow: 20
            green: 50
          grid_options:
            columns: 6
        - type: gauge
          entity: sensor.YOURDEVICE_filter_rest
          name: Filter
          min: 0
          max: 100
          severity:
            red: 0
            yellow: 20
            green: 50
          grid_options:
            columns: 6
        - type: heading
          heading: Temperatures
          heading_style: title
          icon: mdi:thermometer
        - type: tile
          entity: sensor.YOURDEVICE_set_point_cooling
          name: Cold water
          icon: mdi:snowflake
          color: blue
          grid_options:
            columns: 6
        - type: tile
          entity: sensor.YOURDEVICE_set_point_heating
          name: Hot water
          icon: mdi:kettle-steam
          color: red
          grid_options:
            columns: 6
    - type: grid
      cards:
        - type: heading
          heading: Consumption
          heading_style: title
          icon: mdi:chart-bar
        - type: tile
          entity: sensor.YOURDEVICE_water_week
          name: This week
          icon: mdi:calendar-week
          grid_options:
            columns: 4
        - type: tile
          entity: sensor.YOURDEVICE_water_month
          name: This month
          icon: mdi:calendar-month
          grid_options:
            columns: 4
        - type: tile
          entity: sensor.YOURDEVICE_water_year
          name: This year
          icon: mdi:calendar
          grid_options:
            columns: 4
        - type: statistics-graph
          title: Liters per day
          entities:
            - sensor.YOURDEVICE_water_total
          stat_types:
            - change
          period: day
          days_to_show: 7
          chart_type: bar
          grid_options:
            columns: 12
        - type: heading
          heading: Water types
          heading_style: title
          icon: mdi:water
        - type: entities
          entities:
            - entity: sensor.YOURDEVICE_water_classic
              name: Classic
            - entity: sensor.YOURDEVICE_water_medium
              name: Medium
            - entity: sensor.YOURDEVICE_water_still
              name: Still
            - entity: sensor.YOURDEVICE_water_hot
              name: Hot
          grid_options:
            columns: 12
        - type: heading
          heading: Status
          heading_style: title
          icon: mdi:information-outline
        - type: entities
          entities:
            - entity: sensor.YOURDEVICE_last_dispensing
              name: Last dispensing
            - entity: binary_sensor.YOURDEVICE_absence_mode_active
              name: Absence mode
            - entity: binary_sensor.YOURDEVICE_connected
              name: Connected
            - entity: sensor.YOURDEVICE_error_count
              name: Errors
          grid_options:
            columns: 12
```

</details>

## Automation ideas

Replace `YOURDEVICE` with the entity name of your device. You find the exact entity ID under **Settings → Devices & Services → BLANCO →** your device, by clicking an entity.

<details>
<summary><strong>CO2 level is low</strong></summary>

- **Trigger:** numeric state of `sensor.YOURDEVICE_co2_rest` drops below 20
- **Condition (optional):** limit to once per day
- **Action:** send notification "CO2 cartridge almost empty ({{ states('sensor.YOURDEVICE_co2_rest') }} %)"

</details>

<details>
<summary><strong>A device error occurs</strong></summary>

- **Trigger:** state of `binary_sensor.YOURDEVICE_has_error` changes from off to on
- **Action:** send notification "BLANCO device is reporting an error. Please check the BLANCO UNIT App."

</details>

<details>
<summary><strong>Absence mode reminder</strong></summary>

- **Trigger:** person leaves zone Home
- **Condition:** `binary_sensor.YOURDEVICE_absence_mode_active` is off
- **Action:** send notification "Absence mode is not active. Please enable it in the BLANCO app."

</details>

<details>
<summary><strong>Weekly water consumption report</strong></summary>

- **Trigger:** time, every Monday at 08:00
- **Action:** send notification with `{{ states('sensor.YOURDEVICE_water_total') }}` L total, `{{ states('sensor.YOURDEVICE_water_still') }}` L still and `{{ states('sensor.YOURDEVICE_water_medium') }}` L medium

</details>

<details>
<summary><strong>Filter replacement reminder (AQUA)</strong></summary>

- **Trigger:** numeric state of `sensor.YOURDEVICE_filter_remaining_days` drops below 7
- **Condition:** avoid repeating daily, e.g. with the template `{{ now().hour == 9 }}`
- **Action:** send notification "Filter cartridge expires in {{ states('sensor.YOURDEVICE_filter_remaining_days') }} days."

</details>

## Dashboard ideas

Open your dashboard, click the three dots (⋮) in the top right corner, choose **Edit Dashboard** and then **+ Add Card**.

<details>
<summary><strong>Device overview (Entities card)</strong></summary>

Title `BLANCO CHOICE.ALL` with these entities:

- `sensor.YOURDEVICE_online` (name: Last seen)
- `binary_sensor.YOURDEVICE_connected` (name: Connected)
- `sensor.YOURDEVICE_co2_rest` (name: CO2 remaining)
- `sensor.YOURDEVICE_filter_rest` (name: Filter remaining)
- `sensor.YOURDEVICE_set_point_cooling` (name: Cold water temperature)

</details>

<details>
<summary><strong>CO2 and filter fill level (Gauge cards)</strong></summary>

Two gauge cards, one for `sensor.YOURDEVICE_co2_rest` (title CO2 Cartridge) and one for `sensor.YOURDEVICE_filter_rest` (title Filter). Min 0, max 100, segments: 0 red, 20 orange, 50 green.

</details>

<details>
<summary><strong>Water consumption history (History Graph)</strong></summary>

Entities `sensor.YOURDEVICE_water_still`, `sensor.YOURDEVICE_water_medium` and `sensor.YOURDEVICE_water_classic`, hours to show: 24.

</details>

<details>
<summary><strong>Device error (Conditional card)</strong></summary>

Condition `binary_sensor.YOURDEVICE_has_error` is on. Card inside: an Entity card for `binary_sensor.YOURDEVICE_has_error` named "⚠️ Device error active".

</details>

<details>
<summary><strong>Yearly consumption (Statistics Graph)</strong></summary>

Entities `sensor.YOURDEVICE_water_still`, `sensor.YOURDEVICE_water_medium` and `sensor.YOURDEVICE_water_classic`. Stat type: Sum, period: Month or Year.

</details>

## Frequently asked questions

<details>
<summary><strong>The device does not appear after setup. What should I do?</strong></summary>

Wait 30–60 seconds for the first data poll. If it is still missing, check under **Settings → Devices & Services → BLANCO** for error messages.

</details>

<details>
<summary><strong>I get an "Access not granted" message during setup.</strong></summary>

The BLANCO UNIT App has not approved access yet. Open the app near the device via Bluetooth and confirm the request.

</details>

<details>
<summary><strong>Sensors show "Unavailable".</strong></summary>

The device is disconnected from the BLANCO cloud server. Check Wi-Fi and power.

</details>

<details>
<summary><strong>How do I find the exact entity name for my device?</strong></summary>

Go to **Settings → Devices & Services → BLANCO →** your device and click an entity to copy its exact entity ID.

</details>

<details>
<summary><strong>Can I change temperature setpoints in Home Assistant?</strong></summary>

No, setpoints are read-only. Changes must be made in the BLANCO UNIT App.

</details>

<details>
<summary><strong>How often are sensor values updated?</strong></summary>

Every 30 seconds.

</details>

## Support

- Bugs and feature requests: [GitHub Issues](https://github.com/blancoGDPD/blanco-home-assistant/issues)
- Product questions: [BLANCO Service](https://www.blanco.com/int/service/contact-us/)

---

<p align="center">
  <sub>Developed and maintained by BLANCO · <a href="https://www.blanco.com/int/">blanco.com</a> · <a href="https://www.blanco.com/int/legal-references/additional-info/imprint/">Imprint</a> · <a href="https://www.blanco.com/int/company/data-privacy-information-for-blanco-companies/">Privacy</a></sub>
</p>
