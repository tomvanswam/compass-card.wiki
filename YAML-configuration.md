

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

[▶ Watch video](https://raw.githubusercontent.com/wiki/tomvanswam/compass-card/images/template_example_1.mp4)




https://github.com/user-attachments/assets/d1dbd35b-54a1-4e5f-9004-c1e0bf66173c


