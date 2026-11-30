# Homematic & Homematic IP + Better Thermostat Sync & Heating Dashboard

A Home Assistant automation blueprint and reusable Lovelace dashboard setup designed to bridge **classic Homematic (BidCoS)** and **Homematic IP** thermostats with [Better Thermostat](https://better-thermostat.org).

Because classic Homematic and Homematic IP devices cannot be paired into a single native CCU heating group, this setup lets Home Assistant act as the central controller—keeping your physical wall dials, radiator valves (TRVs), and visual heating schedules completely in sync while protecting your 868 MHz duty cycle.

---

## Features

* **Two-Way Wall Dial Sync:** Turning a Homematic or Homematic IP wall thermostat updates Better Thermostat, and schedule/app changes update the wall unit's display.
* **Mixed-Protocol Support:** Works seamlessly with classic Homematic (`HM-*`), Homematic IP (`HmIP-*`), or mixed rooms.
* **Duty-Cycle Protection:** Includes a 2-second debounce delay (`for: seconds: 2`) so spinning the wall dial does not flood the 868 MHz band.
* **Optional Manual-Mode Enforcement:** Automatically switches physical wall thermostats and TRVs back to `heat` (Manual) mode if they ever revert to `auto` (internal week program).
* **Reusable Dashboard Room Panels:** Uses `decluttering-card-plus` and `scheduler-card` to give each room a live thermostat tile and an editable heating schedule with per-room temperature presets.

---

## Prerequisites

Install the following integrations and cards via **HACS** before setting up:

| Component | Type | HACS link |
|-----------|------|-----------|
| [Homematic(IP) Local](https://github.com/danielperna84/custom_homematic) | Integration | custom_homematic |
| [Better Thermostat](https://github.com/KartoffelToby/better_thermostat) | Integration | better_thermostat |
| [Scheduler Component](https://github.com/nielsfaber/scheduler-component) | Integration | scheduler-component |
| [Scheduler Card](https://github.com/nielsfaber/scheduler-card) | Frontend | scheduler-card |
| [Decluttering Card Plus](https://github.com/custom-cards/decluttering-card) | Frontend | decluttering-card-plus |

---

## Step 1: Configure the Scheduler Component

The `scheduler-card` requires the **Scheduler Component** integration as its backend. Without it the card renders but cannot save or restore schedules.

1. Install **Scheduler Component** via HACS and restart Home Assistant.
2. Add the integration via **Settings > Devices & Services > Add Integration > Scheduler**.
3. No further YAML configuration is required; the component manages schedules in its own storage.

---

## Step 2: Import the Automation Blueprint

Click the button below to import the blueprint directly into your Home Assistant instance (replace `<your-username>` and `<your-repo>` with your GitHub details):

```
https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2F<your-username>%2F<your-repo>%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fhomematic_bt_sync.yaml
```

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

## Step 3: Add the Reusable Dashboard Template

1. Open your Home Assistant dashboard, click **Edit Dashboard** (pencil icon) > **three dots menu** > **Raw configuration editor**.
2. Paste the contents of [`dashboards/decluttering_template.yaml`](dashboards/decluttering_template.yaml) at the very top of your dashboard configuration, **above** the `views:` key. A minimal skeleton looks like this:

```yaml
decluttering_templates:
  room_heating_panel:
    # ... (paste contents of decluttering_template.yaml here)

views:
  - title: Home
    cards: []
```

3. Click **Save** and exit the raw editor.

---

## Step 4: Add a Room Card to Your View

Click **+ Add Card** > **Manual**, and paste a configuration like the one in [`dashboards/room_card_example.yaml`](dashboards/room_card_example.yaml) for each room.

### Minimal room card (uses template defaults: 21 / 18 / 16 °C)

```yaml
type: custom:decluttering-card-plus
template: room_heating_panel
variables:
  - title: Living Room
  - bt_entity: climate.bt_living_room
```

### Room card with custom temperature presets

```yaml
type: custom:decluttering-card-plus
template: room_heating_panel
variables:
  - title: Bathroom
  - bt_entity: climate.bt_bathroom
  - comfort_temp: 23
  - eco_temp: 20
  - sleep_temp: 18
```

### Temperature preset summary

Each room card shows a compact summary line between the thermostat tile and the schedule editor:

> **Comfort** 21°C · **Eco** 18°C · **Sleep/Away** 16°C

The values come directly from the `comfort_temp`, `eco_temp`, and `sleep_temp` variables, so overriding them in a room card automatically updates the display.

### Adding valve position or window sensor (optional, per room)

If you want to show a valve position or window sensor for a specific room, wrap the template card in a `vertical-stack` and append an `entities` card:

```yaml
type: vertical-stack
cards:
  - type: custom:decluttering-card-plus
    template: room_heating_panel
    variables:
      - title: Living Room
      - bt_entity: climate.bt_living_room
  - type: entities
    entities:
      - entity: sensor.living_room_trv_valve_position
        name: Valve Position
        icon: mdi:valve
      - entity: binary_sensor.living_room_window
        name: Window
        icon: mdi:window-closed-variant
```
