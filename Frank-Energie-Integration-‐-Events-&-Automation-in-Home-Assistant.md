Welcome to the home-assistant-frank_energie wiki!
This is a first setup and **nothing ** here works.
These are some ideas and some plans for the future.

---

````markdown
# Frank Energie Component — Events & Automation in Home Assistant

The **Frank Energie** integration for Home Assistant provides detailed real-time and historical energy data for your Frank Energie account, including electricity and gas usage, pricing, and connected smart devices such as chargers and batteries. In addition to exposing sensor entities, the component emits **events** that can be used to trigger automations, scripts, or notifications.

---

## Table of Contents

1. [Overview](#overview)  
2. [Events Overview](#events-overview)  
3. [Available Events](#available-events)  
4. [Event Payloads](#event-payloads)  
5. [Using Events in Automations](#using-events-in-automations)  
6. [Example Automations](#example-automations)  

---

## Overview

The Frank Energie component continuously monitors your energy usage and device states. Whenever certain conditions occur — such as price updates, energy thresholds being exceeded, or battery/charger state changes — the integration emits events on Home Assistant’s **event bus**. These events can be captured in automations to perform custom actions like sending notifications, controlling devices, or logging data.

Events provide an **efficient and real-time alternative** to polling sensors for changes.

---

## Events Overview

Events are emitted via Home Assistant’s `hass.bus.fire` mechanism. They include:

- **Frank Energie Price Updates** — fired whenever electricity or gas prices are refreshed.  
- **Smart Device State Changes** — fired when connected chargers or batteries change state.  
- **Energy Threshold Alerts** — emitted when your consumption exceeds configured limits.  

All events include a **payload** dictionary containing relevant data, allowing automations to react dynamically.

---

## Available Events

| Event Name | Description |
|------------|-------------|
| `frank_energie_price_update` | Fired when new electricity or gas price data is available. |
| `frank_energie_charger_update` | Fired when a charger’s state changes (charging, idle, scheduled, etc.). |
| `frank_energie_battery_update` | Fired when a smart battery’s state or summary changes. |
| `frank_energie_energy_threshold` | Fired when total energy usage exceeds user-defined thresholds. |

---

## Event Payloads

The event payload contains context-specific details. Common keys include:

### `frank_energie_price_update`
```yaml
energy_type: "electricity"
period_start: "2026-01-18T15:00:00+01:00"
period_end: "2026-01-18T16:00:00+01:00"
price: 0.345
currency: "EUR"
taxes_included: true
````

### `frank_energie_charger_update`

```yaml
charger_id: "ENODE_1"
state: "charging"
current_power_kw: 3.7
total_energy_kwh: 12.5
```

### `frank_energie_battery_update`

```yaml
battery_id: "BAT_1"
state_of_charge: 85
is_charging: true
current_power_kw: 2.0
```

### `frank_energie_energy_threshold`

```yaml
threshold_type: "daily"
threshold_value_kwh: 30
current_usage_kwh: 31.2
```

---

## Using Events in Automations

Events can be used in Home Assistant automations with the `event` trigger:

```yaml
trigger:
  - platform: event
    event_type: frank_energie_price_update
```

The event payload is accessible in the automation using `trigger.event.data`. For example:

```yaml
action:
  - service: notify.mobile_app
    data:
      title: "Energy Price Alert"
      message: >
        Electricity price for {{ trigger.event.data.period_start }}
        is now {{ trigger.event.data.price }} {{ trigger.event.data.currency }}
```

You can filter events using **conditions**:

```yaml
condition:
  - condition: template
    value_template: "{{ trigger.event.data.price > 0.35 }}"
```

---

## Example Automations

### 1. Notify When Electricity Price is High

```yaml
alias: Notify High Electricity Price
trigger:
  - platform: event
    event_type: frank_energie_price_update
condition:
  - condition: template
    value_template: "{{ trigger.event.data.price > 0.35 }}"
action:
  - service: notify.mobile_app
    data:
      title: "High Electricity Price"
      message: "Price is now {{ trigger.event.data.price }} EUR/kWh"
```

### 2. Turn Off Charger at Night

```yaml
alias: Stop Charger at Night
trigger:
  - platform: event
    event_type: frank_energie_charger_update
condition:
  - condition: time
    after: "23:00:00"
    before: "06:00:00"
  - condition: template
    value_template: "{{ trigger.event.data.state == 'charging' }}"
action:
  - service: switch.turn_off
    target:
      entity_id: switch.home_charger
```

### 3. Alert When Daily Energy Usage Exceeds Threshold

```yaml
alias: Daily Usage Alert
trigger:
  - platform: event
    event_type: frank_energie_energy_threshold
condition:
  - condition: template
    value_template: "{{ trigger.event.data.threshold_type == 'daily' }}"
action:
  - service: notify.mobile_app
    data:
      title: "Energy Threshold Exceeded"
      message: "You have used {{ trigger.event.data.current_usage_kwh }} kWh today."
```

---

## Notes

* Events are **real-time**, so automations respond immediately without polling sensors.
* Ensure you use **template conditions** to filter events by relevant parameters.
* Events for chargers and batteries are only fired if the devices are actively reporting data.

```

---

This is **ready to paste** into a GitHub wiki page — all tables, headings, and code blocks will render correctly.  

If you want, I can also **add GitHub-specific formatting for a Table of Contents with clickable links** so users can jump to each section in the wiki. This is a nice touch for readability. Do you want me to do that?
```
