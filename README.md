# Homematic & Homematic IP + Better Thermostat Sync & Heating Dashboard

A Home Assistant automation blueprint and reusable Lovelace dashboard setup designed to bridge **classic Homematic (BidCoS)** and **Homematic IP** thermostats with [Better Thermostat](https://better-thermostat.org).

Because classic Homematic and Homematic IP devices cannot be paired into a single native CCU heating group, this setup lets Home Assistant act as the central controller—keeping your physical wall dials, radiator valves (TRVs), and visual heating schedules completely in sync while protecting your 868 MHz duty cycle.

---

## Features

* **Two-Way Wall Dial Sync:** Turning a Homematic or Homematic IP wall thermostat updates Better Thermostat, and schedule/app changes update the wall unit's display.
* **Mixed-Protocol Support:** Works seamlessly with classic Homematic (`HM-*`), Homematic IP (`HmIP-*`), or mixed rooms.
* **Duty-Cycle Protection:** Includes a 2-second debounce delay (`for: seconds: 2`) so spinning the wall dial does not flood the 868 MHz band.
* **Optional Manual-Mode Enforcement:** Automatically switches physical wall thermostats and TRVs back to `heat` (Manual) mode if they ever revert to `auto` (internal week program).
* **Reusable Dashboard Room Panels:** Uses `decluttering-card` and `scheduler-card` to give each room a live thermostat tile, valve position badge, window status badge, and editable heating schedule.

---

## Prerequisites

Install the following integrations/cards via **HACS** before setting up:

1. **[Homematic(IP) Local](https://github.com)** (or native Homematic integration)
2. **[Better Thermostat](https://github.com)**
3. **[Scheduler Component](https://github.com)** + **[Scheduler Card](https://github.com)**
4. **[Decluttering Card](https://github.com)**

---

## Step 1: Import the Automation Blueprint

Click the button below to import the blueprint directly into your Home Assistant instance:

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://home-assistant.io)](https://home-assistant.io<your-username>%2F<your-repo>%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fhomematic_bt_sync.yaml)

### Configuring Better Thermostat & the Blueprint
1. **Better Thermostat Setup:**
   * Assign your physical radiator valve(s) (`climate.*`) as **The real thermostat**.
   * Assign your wall thermostat's temperature reading (`sensor.*`) as the **Room temperature sensor** (do *not* add the wall unit as a real thermostat, or Better Thermostat will push calibration offsets to its screen).
   * Set all physical Homematic/HmIP thermostats to **Manual** mode in your CCU/RaspberryMatic and clear internal schedules.
2. **Blueprint Setup:**
   * Go to **Settings > Automations & Scenes > Blueprints** and open **Sync Homematic Wall Dial & Better Thermostat**.
   * Select your **Homematic Wall Thermostat** (`climate.*`) and your **Better Thermostat Entity** (`climate.*`).
   * *(Optional)* Enable **Force Manual Mode** and select your physical TRVs to prevent internal `auto` schedules from taking over.

---

## Step 2: Add the Reusable Dashboard Template

1. Open your Home Assistant dashboard, click **Edit Dashboard** (pencil icon) > **three dots menu** > **Raw configuration editor**.
2. Paste the contents of [`dashboards/decluttering_template.yaml`](dashboards/decluttering_template.yaml) at the very top of your dashboard configuration (above `views:`):

```yaml
decluttering_templates:
  room_heating_panel:
    default:
      - icon: mdi:radiator
    card:
      type: vertical-stack
      cards:
        - type: tile
          entity: '[[bt_entity]]'
          name: '[[title]]'
          icon: '[[icon]]'
          state_content:
            - state
            - current_temperature
            - temperature
          features:
            - type: target-temperature

        - type: horizontal-stack
          cards:
            - type: entity
              entity: '[[valve_sensor]]'
              name: Valve Position
              icon: mdi:valve
            - type: entity
              entity: '[[window_sensor]]'
              name: Window
              icon: mdi:window-closed-variant

        - type: custom:scheduler-card
          title: '[[title]] Schedule'
          discover_existing: false
          include:
            - '[[bt_entity]]'
          customize:
            climate:
              actions:
                - service: climate.set_temperature
                  name: "Comfort (21°C)"
                  icon: mdi:sofa
                  variables:
                    temperature:
                      min: 20
                      max: 23
                      step: 0.5
                      default: 21
                - service: climate.set_temperature
                  name: "Eco (18°C)"
                  icon: mdi:leaf
                  variables:
                    temperature:
                      min: 16
                      max: 19.5
                      step: 0.5
                      default: 18
                - service: climate.set_temperature
                  name: "Sleep / Away (16°C)"
                  icon: mdi:weather-night
                  variables:
                    temperature:
                      min: 14
                      max: 17
                      step: 0.5
                      default: 16
          display_options:
            primary_info: "{action}"
            secondary_info:
              - relative-time
              - days
            icon: action
```

3. Click **Save** and exit the raw editor.

---

## Step 3: Add a Room Card to Your View

Click **+ Add Card** > **Manual**, and paste the configuration from [`dashboards/room_card_example.yaml`](dashboards/room_card_example.yaml) for each room:

```yaml
type: custom:decluttering-card-plus
template: room_heating_panel
variables:
  - title: Living Room
  - bt_entity: climate.bt_living_room
  - valve_sensor: sensor.living_room_trv_valve_position
  - window_sensor: binary_sensor.living_room_window

```
