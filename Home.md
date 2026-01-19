Welcome to the home-assistant-frank_energie wiki!

Create a sensor that gives percentage in costs for today (this can be used with the automation blueprint "color_from_sensor")
```
template:
  - sensor:
    - name: Huidige uurprijs tov vandaag
      unique_id: sensor.procent
      unit_of_measurement: '%'
      icon: mdi:power-plug-outline
      state_class: measurement
      state: >
        {% if not states('sensor.frank_energie_prijzen_huidige_elektriciteitsprijs_all_in') == 'unavailable' %}
           {{ ((states('sensor.frank_energie_prijzen_huidige_elektriciteitsprijs_all_in') | float(default=0) - states('sensor.frank_energie_prijzen_laagste_elektriciteitsprijs_vandaag_all_in') | float(default=0)) / (states('sensor.frank_energie_prijzen_hoogste_elektriciteitsprijs_vandaag_all_in') | float(default=0) - states('sensor.frank_energie_prijzen_laagste_elektriciteitsprijs_vandaag_all_in') | float(default=0))*100) | round(0,default=0) }}
        {% else %}
           {{ 'unavailable' }}
        {% endif %}
```