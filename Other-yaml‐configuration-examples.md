This page provides some examples on more complex configurations that require yaml editing

## Using Templates
In case the configation options are still not sufficient or you need to invoke external triggers, you can embed the card to enable templating
The below examples uses [card-templater](https://github.com/gadgetchnnel/lovelace-card-templater) but there may be alternatives to achieve the same.

```
type: custom:card-templater
card:
  type: custom:compass-card
  indicator_sensors:
    - sensor: sun.sun
      attribute: azimuth
      indicator:
        image: mdi:weather-sunny
        color: orange
        size: 50
        radius_template: |
          {{ states('input_number.testinputnumber') }}
  value_sensors:
    - sensor: input_number.testinputnumber
  header:
    title:
      value: test config card template
  compass:
    north:
      show: true
    circle:
      color: green
      show_template: |
        {{ is_state('input_boolean.testboolean', 'on') }}
    ticks:
      show: false
      step: 22.5
      color: green
entities:
  - sun.sun
  - input_number.testinputnumber
  - input_number.testboolean
```

https://github.com/user-attachments/assets/d1dbd35b-54a1-4e5f-9004-c1e0bf66173c

## Dynamic style (bands)
The below example shows how to change the indicator image based on a value from another sensor.
In this example, sensor.moon_phase_index is a template sensor, based on a moon_phase integration which presents the phase/state in the form of a number.

![Default](https://github.com/tomvanswam/compass-card/wiki/images/dynamic-indicator-example-1a.png?raw=true)
```
type: custom:compass-card
card_mod:
  style: |
    ha-card {
      background: none;
      border-width: 0px !important;
    }
    circle {
        stroke-width: 0px
      }
indicator_sensors:
  - sensor: sun.sun
    attribute: azimuth
    indicator:
      image: /local/pictures/sun_1.png
      radius: 10
      size: 30
      color: orange
      show: false
      dynamic_style:
        sensor: sun.sun
        attribute: elevation
        bands:
          - from_value: 0
            radius: 90
            show: true
    state_abbreviation:
      show: false
  - sensor: sensor.moon_api
    attribute: moon_azimuth
    state_abbreviation:
      show: false
    indicator:
      size: 20
      show: false
      image: mdi:abacus
      dynamic_style:
        sensor: sensor.moon_phase_index
        bands:
          - from_value: 0
            radius: 80
            show: true
            image: /local/pictures/moon_phases/new_moon.png
          - from_value: 1
            show: true
            image: /local/pictures/moon_phases/waxing_crescent.png
          - from_value: 2
            show: true
            image: /local/pictures/moon_phases/first_quarter.png
          - from_value: 3
            show: true
            image: /local/pictures/moon_phases/waxing_gibbous.png
          - from_value: 4
            show: true
            image: /local/pictures/moon_phases/full_moon.png
          - from_value: 5
            show: true
            image: /local/pictures/moon_phases/waning_gibbous.png
          - from_value: 6
            show: true
            image: /local/pictures/moon_phases/last_quarter.png
          - from_value: 7
            show: true
            image: /local/pictures/moon_phases/waning_crescent.png
compass:
  circle:
    background_image: |
      /local/pictures/earth_rotating.gif
    show: false
  north:
    show: true
  east:
    show: true
  west:
    show: true
  south:
    show: true
value_sensors:
  - sensor: ""
```

![Default](https://github.com/tomvanswam/compass-card/wiki/images/dynamic-indicator-example-1b.png?raw=true)



